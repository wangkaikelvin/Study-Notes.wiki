# soong_ui的执行
soong/soog_ui.bash
```go
# Bootstrap microfactory from source if necessary and use it to build the
# soong_ui binary, then run soong_ui.
function run_go
{
    .....
    ${mf_cmd} -s "${mf_src }" -b "${mf_bin}" \
            -pkg-path "android/soong=${TOP}/build/soong" -trimpath "${TOP}/build/soong" \
            -o "${soong_ui_bin}" android/soong/cmd/soong_ui

    if [ $from_src -eq 1 ]; then
        echo "${mf_version}" >"${mf_version_file}"
    fi

    exec "${out_dir}/soong_ui" "$@"
}
```
**soong/cmd/soong_ui/main.go**
```go
func main() {
	log := logger.New(os.Stderr)
	defer log.Cleanup()

	if len(os.Args) < 2 || !inList("--make-mode", os.Args) {
		log.Fatalln("The `soong` native UI is not yet available.") } ctx, cancel := context.WithCancel(context.Background()) defer cancel()

	trace := tracer.New(log)
	defer trace.Close()

	build.SetupSignals(log, cancel, func() {
		trace.Close()
		log.Cleanup()
	})

	buildCtx := build.Context{&build.ContextImpl{
		Context:        ctx,
		Logger:         log,
		Tracer:         trace,
		StdioInterface: build.StdioImpl{},
	}}
	config := build.NewConfig(buildCtx, os.Args[1:]...)

	log.SetVerbose(config.IsVerbose())
	build.SetupOutDir(buildCtx, config)

	if config.Dist() {
		logsDir := filepath.Join(config.DistDir(), "logs")
		os.MkdirAll(logsDir, 0777)
		log.SetOutput(filepath.Join(logsDir, "soong.log"))
		trace.SetOutput(filepath.Join(logsDir, "build.trace"))
	} else {
		log.SetOutput(filepath.Join(config.OutDir(), "soong.log"))
		trace.SetOutput(filepath.Join(config.OutDir(), "build.trace"))
	}

	if start, ok := os.LookupEnv("TRACE_BEGIN_SOONG"); ok {
		if !strings.HasSuffix(start, "N") {
			if start_time, err := strconv.ParseUint(start, 10, 64); err == nil {
				log.Verbosef("Took %dms to start up.",
					time.Since(time.Unix(0, int64(start_time))).Nanoseconds()/time.Millisecond.Nanoseconds())
				buildCtx.CompleteTrace("startup", start_time, uint64(time.Now().UnixNano()))
			}
		}
	}

	build.Build(buildCtx, config, build.BuildAll)
}
```

首先会注册信号处理函数：  
```go
	build.SetupSignals(log, cancel, func() {
		trace.Close()
		log.Cleanup()
	})
```
最后比较关键:  
```go
	build.Build(buildCtx, config, build.BuildAll)
```

build/soong/ui/build/build.go
```go
// Build the tree. The 'what' argument can be used to chose which components of
// the build to run.
func Build(ctx Context, config Config, what int) {
	ctx.Verboseln("Starting build with args:", config.Arguments())
	ctx.Verboseln("Environment:", config.Environment().Environ())

	if inList("help", config.Arguments()) {
		cmd := exec.CommandContext(ctx.Context, "make", "-f", "build/core/help.mk")
		cmd.Env = config.Environment().Environ()
		cmd.Stdout = ctx.Stdout()
		cmd.Stderr = ctx.Stderr()
		if err := cmd.Run(); err != nil {
			ctx.Fatalln("Failed to run make:", err)
		}
		return
	}

	SetupOutDir(ctx, config)

	if what&BuildProductConfig != 0 {
		// Run make for product config
		runMakeProductConfig(ctx, config)
	}

	if what&BuildSoong != 0 {
		// Run Soong
		runSoongBootstrap(ctx, config)
		runSoong(ctx, config)
	}

	if what&BuildKati != 0 {
		// Run ckati
		runKati(ctx, config)
	}

	if what&BuildNinja != 0 {
		// Write combined ninja file
		createCombinedBuildNinjaFile(ctx, config)

		// Run ninja
		runNinja(ctx, config)
	}
}
```
runMakeProductConfig分析：  
```go
func runMakeProductConfig(ctx Context, config Config) {
	// Variables to export into the environment of Kati/Ninja
	exportEnvVars := []string{
		// So that we can use the correct TARGET_PRODUCT if it's been
		// modified by PRODUCT-* arguments
		"TARGET_PRODUCT",

		// compiler wrappers set up by make
		"CC_WRAPPER",
		"CXX_WRAPPER",

		// ccache settings
		"CCACHE_COMPILERCHECK",
		"CCACHE_SLOPPINESS",
		"CCACHE_BASEDIR",
		"CCACHE_CPP2",
	}

	// Variables to print out in the top banner
	bannerVars := []string{
		"PLATFORM_VERSION_CODENAME",
		"PLATFORM_VERSION",
		"TARGET_PRODUCT",
		"TARGET_BUILD_VARIANT",
		"TARGET_BUILD_TYPE",
		"TARGET_BUILD_APPS",
		"TARGET_ARCH",
		"TARGET_ARCH_VARIANT",
		"TARGET_CPU_VARIANT",
		"TARGET_2ND_ARCH",
		"TARGET_2ND_ARCH_VARIANT",
		"TARGET_2ND_CPU_VARIANT",
		"HOST_ARCH",
		"HOST_2ND_ARCH",
		"HOST_OS",
		"HOST_OS_EXTRA",
		"HOST_CROSS_OS",
		"HOST_CROSS_ARCH",
		"HOST_CROSS_2ND_ARCH",
		"HOST_BUILD_TYPE",
		"BUILD_ID",
		"OUT_DIR",
		"AUX_OS_VARIANT_LIST",
		"TARGET_BUILD_PDK",
		"PDK_FUSION_PLATFORM_ZIP",
	}

	allVars := append(append([]string{
		// Used to execute Kati and Ninja
		"NINJA_GOALS",
		"KATI_GOALS",
	}, exportEnvVars...), bannerVars...)

	make_vars, err := DumpMakeVars(ctx, config, config.Arguments(), []string{
		filepath.Join(config.SoongOutDir(), "soong.variables"),
	}, allVars)
	if err != nil {
		ctx.Fatalln("Error dumping make vars:", err)
	}

	// Print the banner like make does
	fmt.Fprintln(ctx.Stdout(), "============================================")
	for _, name := range bannerVars {
		if make_vars[name] != "" {
			fmt.Fprintf(ctx.Stdout(), "%s=%s\n", name, make_vars[name])
		}
	}
	fmt.Fprintln(ctx.Stdout(), "============================================")

	// Populate the environment
	env := config.Environment()
	for _, name := range exportEnvVars {
		if make_vars[name] == "" {
			env.Unset(name)
		} else {
			env.Set(name, make_vars[name])
		}
	}

	config.SetKatiArgs(strings.Fields(make_vars["KATI_GOALS"]))
	config.SetNinjaArgs(strings.Fields(make_vars["NINJA_GOALS"]))
}
```
DumpMakeVars分析：  
```go
// DumpMakeVars can be used to extract the values of Make variables after the
// product configurations are loaded. This is roughly equivalent to the
// `get_build_var` bash function.
//
// goals can be used to set MAKECMDGOALS, which emulates passing arguments to
// Make without actually building them. So all the variables based on
// MAKECMDGOALS can be read.
//
// extra_targets adds real arguments to the make command, in case other targets
// actually need to be run (like the Soong config generator).
//
// vars is the list of variables to read. The values will be put in the
// returned map.
func DumpMakeVars(ctx Context, config Config, goals, extra_targets, vars []string) (map[string]string, error) {
	ctx.BeginTrace("dumpvars")
	defer ctx.EndTrace()

	cmd := exec.CommandContext(ctx.Context,
		"make",
		"--no-print-directory",
		"-f", "build/core/config.mk",
		"dump-many-vars",
		"CALLED_FROM_SETUP=true",
		"BUILD_SYSTEM=build/core",
		"MAKECMDGOALS="+strings.Join(goals, " "),
		"DUMP_MANY_VARS="+strings.Join(vars, " "),
		"OUT_DIR="+config.OutDir())
	cmd.Env = config.Environment().Environ()
	cmd.Args = append(cmd.Args, extra_targets...)
	// TODO: error out when Stderr contains any content
	cmd.Stderr = ctx.Stderr()
	ctx.Verboseln(cmd.Path, cmd.Args)
	output, err := cmd.Output()
	if err != nil {
		return nil, err
	}

	ret := make(map[string]string, len(vars))
	for _, line := range strings.Split(string(output), "\n") {
		if len(line) == 0 {
			continue
		}

		if key, value, ok := decodeKeyValue(line); ok {
			if value, ok = singleUnquote(value); ok {
				ret[key] = value
				ctx.Verboseln(key, value)
			} else {
				return nil, fmt.Errorf("Failed to parse make line: %q", line)
			}
		} else {
			return nil, fmt.Errorf("Failed to parse make line: %q", line)
		}
	}

	return ret, nil
}
```
Go相关：  
```go
func (c *Cmd) Output() ([]byte, error)
```
>Output runs the command and returns its standard output. Any returned error will usually be of type *ExitError.  
>If c.Stderr was nil, Output populates ExitError.Stderr.  
  

分析cofig.mk  
include $(BUILD_SYSTEM)/envsetup.mk  
include $(BUILD_SYSTEM)/clang/versions.mk  
include $(BUILD_SYSTEM)/combo/javac.mk  
JACK := $(HOST_OUT_EXECUTABLES)/jack  
ifndef KATI  
include $(BUILD_SYSTEM)/ninja_config.mk  
include $(BUILD_SYSTEM)/soong_config.mk  
endif  

include $(BUILD_SYSTEM)/dumpvar.mk  

$(BUILD_SYSTEM) 为build/core/ 但是用的是/build/make/core/  
core -> /home/kelvin/os/android-8.0.0_r4/build/make/core

下一步，执行build/soong/ui/build/build.go  
```go
func Build(ctx Context, config Config, what int) {
    ......
	if what&BuildProductConfig != 0 {
		// Run make for product config
		runMakeProductConfig(ctx, config)
	}

	if what&BuildSoong != 0 {
		// Run Soong
		runSoongBootstrap(ctx, config)
		runSoong(ctx, config)
	}
    ......
}
```
runSoongBootstrap soong/ui/build/soong.go  
```go
func runSoongBootstrap(ctx Context, config Config) {
	ctx.BeginTrace("bootstrap soong")
	defer ctx.EndTrace()

	cmd := exec.CommandContext(ctx.Context, "./bootstrap.bash")
	env := config.Environment().Copy()
	env.Set("BUILDDIR", config.SoongOutDir())
	cmd.Env = env.Environ()
	cmd.Stdout = ctx.Stdout()
	cmd.Stderr = ctx.Stderr()
	ctx.Verboseln(cmd.Path, cmd.Args)
	if err := cmd.Run(); err != nil {
		if e, ok := err.(*exec.ExitError); ok {
			ctx.Fatalln("soong bootstrap failed with:", e.ProcessState.String())
		} else {
			ctx.Fatalln("Failed to run soong bootstrap:", err)
		}
	}
}
```
这里的bootstrap.bash是哪一个？  build/soong/bootstrap.bash  
```bash
if [[ $# -eq 0 ]]; then
    mkdir -p $BUILDDIR

    if [[ $(find $BUILDDIR -maxdepth 1 -name Android.bp) ]]; then
      echo "FAILED: The build directory must not be a source directory"
      exit 1
    fi

    export SRCDIR_FROM_BUILDDIR=$(build/soong/scripts/reverse_path.py "$BUILDDIR")

    sed -e "s|@@BuildDir@@|${BUILDDIR}|" \
        -e "s|@@SrcDirFromBuildDir@@|${SRCDIR_FROM_BUILDDIR}|" \
        -e "s|@@PrebuiltOS@@|${PREBUILTOS}|" \
        "$SRCDIR/build/soong/soong.bootstrap.in" > $BUILDDIR/.soong.bootstrap
    ln -sf "${SRCDIR_FROM_BUILDDIR}/build/soong/soong.bash" $BUILDDIR/soong
fi

"$SRCDIR/build/blueprint/bootstrap.bash" "$@"
```
这个片段会执行两次。 区别$#:Number of arguments passed to script  
生成的文件：  
BUILDDIR="out/soong"  
SRCDIR_FROM_BUILDDIR="../.."  
PREBUILTOS="linux-x86"  
创建软链接：out/soong/soong -> ../../build/soong/soong.bash  

最后执行
```bash
"$SRCDIR/build/blueprint/bootstrap.bash" "$@"
```
注意两个脚本会执行多次，每次执行时，其中的某些参数会有些变化。  
在这个脚本文件里，生成out/soong/.minibootstrap/目录，并生成相应的文件。  

```bash
$IN > $BUILDDIR/.minibootstrap/build.ninja
```
第一次执行时，$IN为build/soong/build.ninja.in
    
```bash
echo "BOOTSTRAP=\"${BOOTSTRAP}\"" > $BUILDDIR/.blueprint.bootstrap
echo "BOOTSTRAP_MANIFEST=\"${BOOTSTRAP_MANIFEST}\"" >> $BUILDDIR/.blueprint.bootstrap
```
生成 out/soong/.blueprint.bootstrap

```bash
sed -e "s|@@SrcDir@@|$SRCDIR|g"                        \
    -e "s|@@BuildDir@@|$BUILDDIR|g"                    \
    -e "s|@@GoRoot@@|$GOROOT|g"                        \
    -e "s|@@GoCompile@@|$GOCOMPILE|g"                  \
    -e "s|@@GoLink@@|$GOLINK|g"                        \
    -e "s|@@Bootstrap@@|$BOOTSTRAP|g"                  \
    -e "s|@@BootstrapManifest@@|$BOOTSTRAP_MANIFEST|g" \
    $IN > $BUILDDIR/.minibootstrap/build.ninja
```
这段脚本的,将$BUILDDIR/.minibootstrap/build.ninja里的某些内容进行替换：  
>ninja_required_version = 1.7.0
>
>g.bootstrap.buildDir = out/soong
>
>g.bootstrap.BinDir = ${g.bootstrap.buildDir}/.bootstrap/bin
>
>g.bootstrap.bootstrapCmd = ./bootstrap.bash
>
>g.bootstrap.compileCmd = ./prebuilts/go/linux-x86//pkg/tool/linux_amd64/compile
>
>g.bootstrap.goRoot = ./prebuilts/go/linux-x86/
>
>g.bootstrap.goTestMainCmd = ${g.bootstrap.buildDir}/.bootstrap/bin/gotestmain
>
>g.bootstrap.goTestRunnerCmd = ${g.bootstrap.buildDir}/.bootstrap/bin/gotestrunner
>
>g.bootstrap.linkCmd = ./prebuilts/go/linux-x86//pkg/tool/linux_amd64/link
>
>g.bootstrap.srcDir = .
>
>builddir = ${g.bootstrap.buildDir}/.minibootstrap

回过头来，执行下面一句 runSoong(ctx, config)
```go
func Build(ctx Context, config Config, what int) {
    ......
if what&BuildSoong != 0 {
    // Run Soong
    runSoongBootstrap(ctx, config)
    runSoong(ctx, config)
}

if what&BuildKati != 0 {
    // Run ckati
    runKati(ctx, config)
}

if what&BuildNinja != 0 {
    // Write combined ninja file
    createCombinedBuildNinjaFile(ctx, config)

    // Run ninja
    runNinja(ctx, config)
}
}
```
其执行过程如下：build/soong/ui/build/soong.go  
```go
func runSoong(ctx Context, config Config) {
	ctx.BeginTrace("soong")
	defer ctx.EndTrace()

	cmd := exec.CommandContext(ctx.Context, filepath.Join(config.SoongOutDir(), "soong"), "-w", "dupbuild=err")
	if config.IsVerbose() {
		cmd.Args = append(cmd.Args, "-v")
	}
	env := config.Environment().Copy()
	env.Set("SKIP_NINJA", "true")
	cmd.Env = env.Environ()
	cmd.Stdin = ctx.Stdin()
	cmd.Stdout = ctx.Stdout()
	cmd.Stderr = ctx.Stderr()
	ctx.Verboseln(cmd.Path, cmd.Args)
	if err := cmd.Run(); err != nil {
		if e, ok := err.(*exec.ExitError); ok {
			ctx.Fatalln("soong bootstrap failed with:", e.ProcessState.String())
		} else {
			ctx.Fatalln("Failed to run soong bootstrap:", err)
		}
	}
}
```
其中，filepath.Join(config.SoongOutDir(), "soong")为out/soong/soong  
而out/soong/soong为软链接，../../build/soong/soong.bash
所以，会执行该脚本。
soog/soog.bash:
```bash
BUILDDIR="${BUILDDIR}" NINJA="prebuilts/build-tools/${PREBUILTOS}/bin/ninja" build/blueprint/blueprint.bash "$@"
```
所以，又会执行build/blueprint/blueprint.bash  
关键代码如下：  
```bash
# Build minibp and the primary build.ninja
"${NINJA}" -w dupbuild=err -f "${BUILDDIR}/.minibootstrap/build.ninja"

# Build the primary builder and the main build.ninja
"${NINJA}" -w dupbuild=err -f "${BUILDDIR}/.bootstrap/build.ninja"

# SKIP_NINJA can be used by wrappers that wish to run ninja themselves.
if [ -z "$SKIP_NINJA" ]; then
    "${NINJA}" -w dupbuild=err -f "${BUILDDIR}/build.ninja" "$@"
else
    exit 0
fi
```
这里开始编译前面生成的build.ninja文件.
这里重点回顾下这两个build.ninja文件是如何生成的。  
${BUILDDIR}/.minibootstrap/build.ninja来自build/soong/build.ninja.in  
${BUILDDIR}/.bootstrap/build.ninja则由${BUILDDIR}/.minibootstrap/build.ninja生成。

out/soong/.bootstrap/bin/soong_build out/soong/build.ninja则由上一步生成。

再回到build.go继续分析：,执行runKati  
```go
func Build(ctx Context, config Config, what int) {
    ... ...
	if what&BuildSoong != 0 {
		// Run Soong
		runSoongBootstrap(ctx, config)
		runSoong(ctx, config)
	}

	if what&BuildKati != 0 {
		// Run ckati
		runKati(ctx, config)
	}

	if what&BuildNinja != 0 {
		// Write combined ninja file
		createCombinedBuildNinjaFile(ctx, config)

		// Run ninja
		runNinja(ctx, config)
	}
}
```
build/soong/ui/kati.go  
```go
func runKati(ctx Context, config Config) {
	ctx.BeginTrace("kati")
	defer ctx.EndTrace()

	genKatiSuffix(ctx, config)

	executable := "prebuilts/build-tools/" + config.HostPrebuiltTag() + "/bin/ckati"
	args := []string{
		"--ninja",
		"--ninja_dir=" + config.OutDir(),
		"--ninja_suffix=" + config.KatiSuffix(),
		"--regen",
		"--ignore_optional_include=" + filepath.Join(config.OutDir(), "%.P"),
		"--detect_android_echo",
		"--color_warnings",
		"--gen_all_targets",
		"-f", "build/core/main.mk",
	}

	if !config.Environment().IsFalse("KATI_EMULATE_FIND") {
		args = append(args, "--use_find_emulator")
	}

	args = append(args, config.KatiArgs()...)

	args = append(args,
		"BUILDING_WITH_NINJA=true",
		"SOONG_ANDROID_MK="+config.SoongAndroidMk(),
		"SOONG_MAKEVARS_MK="+config.SoongMakeVarsMk())

	if config.UseGoma() {
		args = append(args, "-j"+strconv.Itoa(config.Parallel()))
	}

	cmd := exec.CommandContext(ctx.Context, executable, args...)
	cmd.Env = config.Environment().Environ()
	pipe, err := cmd.StdoutPipe()
	if err != nil {
		ctx.Fatalln("Error getting output pipe for ckati:", err)
	}
	cmd.Stderr = cmd.Stdout

	ctx.Verboseln(cmd.Path, cmd.Args)
	if err := cmd.Start(); err != nil {
		ctx.Fatalln("Failed to run ckati:", err)
	}

	katiRewriteOutput(ctx, pipe)

	if err := cmd.Wait(); err != nil {
		if e, ok := err.(*exec.ExitError); ok {
			ctx.Fatalln("ckati failed with:", e.ProcessState.String())
		} else {
			ctx.Fatalln("Failed to run ckati:", err)
		}
	}
}
```
这里config.HostPrebuiltTag()为linux-x86  

这一次指定的makefile为build/core/main.mk, 再次进入该函数，但是会有一些区别：  
第一次进入的时候，没有定义KATI, 这一次进入的时候则定义定KATI. 所以会进入到不同的分支。   
这其中有一个很关键的函数：  
```make
$(foreach mk,$(subdir_makefiles),$(info [$(call inc_and_print,subdir_makefiles_inc)/$(subdir_makefiles_total)] including $(mk) ...)$(eval include $(mk)))
```
回到kati.go，继续分析：  
在该函数内有一个关键点函数katiRewriteOutput()  
```go
var katiIncludeRe = regexp.MustCompile(`^(\[\d+/\d+] )?including [^ ]+ ...$`)
verbose := katiIncludeRe.MatchString(line)
```
在terminal看到的include xx.mk进度的语句：  
```go
		if smartTerminal && verbose {
            ... ...
			// Move to the beginning on the line, print the output, then clear
			// the rest of the line.
			fmt.Fprint(ctx.Stdout(), "\r", line, "\x1b[K")
			haveBlankLine = false
			continue
		} 
```


这里涉及到的go相关的信息，
```go
func (c *Cmd) StdoutPipe() (io.ReadCloser, error)
func (c *Cmd) Start() error
func NewScanner(r io.Reader) *Scanner
func (s *Scanner) Scan() h
```
回到build.go继续下面的分析：  
```go
func Build(ctx Context, config Config, what int) {
    ... ...
	if what&BuildKati != 0 {
		// Run ckati
		runKati(ctx, config)
	}

	if what&BuildNinja != 0 {
		// Write combined ninja file
		createCombinedBuildNinjaFile(ctx, config)

		// Run ninja
		runNinja(ctx, config)
	}
}
```
现在分析createCombinedBuildNinjaFile build/soong/ui/build/build.go :
```go
func createCombinedBuildNinjaFile(ctx Context, config Config) {
	file, err := os.Create(config.CombinedNinjaFile())
	if err != nil {
		ctx.Fatalln("Failed to create combined ninja file:", err)
	}
	defer file.Close()

	if err := combinedBuildNinjaTemplate.Execute(file, config); err != nil {
		ctx.Fatalln("Failed to write combined ninja file:", err)
	}
}
```
config.CombinedNinjaFile()为 out/combined-aosp_arm.ninja  
该文件的值为：  
builddir = out  
include out/build-aosp_arm.ninja  
include out/soong/build.ninja  
build out/combined-aosp_arm.ninja: phony out/soong/build.ninja  


回到build.go继续下面的分析：  
```go
func Build(ctx Context, config Config, what int) {
    .....
		// Run ninja
		runNinja(ctx, config)
	}
}
```
runNinja的实现 build/soong/ui/build/ninja.go  
```go
func runNinja(ctx Context, config Config) {
	ctx.BeginTrace("ninja")
	defer ctx.EndTrace()

	executable := "prebuilts/build-tools/" + config.HostPrebuiltTag() + "/bin/ninja"
	args := []string{
		"-d", "keepdepfile",
	}

	args = append(args, config.NinjaArgs()...)

	var parallel int
	if config.UseGoma() {
		parallel = config.RemoteParallel()
	} else {
		parallel = config.Parallel()
	}
	args = append(args, "-j", strconv.Itoa(parallel))
	if config.keepGoing != 1 {
		args = append(args, "-k", strconv.Itoa(config.keepGoing))
	}

	args = append(args, "-f", config.CombinedNinjaFile())

	if config.IsVerbose() {
		args = append(args, "-v")
	}
	args = append(args, "-w", "dupbuild=err")

	env := config.Environment().Copy()
	env.AppendFromKati(config.KatiEnvFile())

	// Allow both NINJA_ARGS and NINJA_EXTRA_ARGS, since both have been
	// used in the past to specify extra ninja arguments.
	if extra, ok := env.Get("NINJA_ARGS"); ok {
		args = append(args, strings.Fields(extra)...)
	}
	if extra, ok := env.Get("NINJA_EXTRA_ARGS"); ok {
		args = append(args, strings.Fields(extra)...)
	}

	if _, ok := env.Get("NINJA_STATUS"); !ok {
		env.Set("NINJA_STATUS", "[%p %f/%t] ")
	}

	cmd := exec.CommandContext(ctx.Context, executable, args...)
	cmd.Env = env.Environ()
	cmd.Stdin = ctx.Stdin()
	cmd.Stdout = ctx.Stdout()
	cmd.Stderr = ctx.Stderr()
	ctx.Verboseln(cmd.Path, cmd.Args)
	startTime := time.Now()
	defer ctx.ImportNinjaLog(filepath.Join(config.OutDir(), ".ninja_log"), startTime)
	if err := cmd.Run(); err != nil {
		if e, ok := err.(*exec.ExitError); ok {
			ctx.Fatalln("ninja failed with:", e.ProcessState.String())
		} else {
			ctx.Fatalln("Failed to run ninja:", err)
		}
	}
}
```
这里的编译工具为  
```go
executable := "prebuilts/build-tools/" + config.HostPrebuiltTag() + "/bin/ninja"  
```
其传入的参数为：
-d keepdepfile -j 8 -f out/combined-aosp_arm.ninja -w dupbuild=err
所以，ninja执行的文件的为out/combined-aosp_arm.ninja,该文件包含了其他之前的编译生成的ninja文件  
>builddir = out  
include out/build-aosp_arm.ninja  
include out/soong/build.ninja  
build out/combined-aosp_arm.ninja: phony out/soong/build.ninja  

<<<<<<< HEAD
那么具体的编译过程是怎样的呢？  
out/build-aosp_arm.ninja这个文件是怎么生成的呢？  
逆向分析：  
最后/bin/ninja执行的-f 参数来自config.CombinedNinjaFile build/soong/ui/build/config.go  
```go
func (c *configImpl) CombinedNinjaFile() string {
	return filepath.Join(c.OutDir(), "combined"+c.KatiSuffix()+".ninja")
}
```
KatiSuffix的设置/build/soong/ui/build/kati.go.  
```go
var combinedBuildNinjaTemplate = template.Must(template.New("combined").Parse(`
builddir = {{.OutDir}}
include {{.KatiNinjaFile}}
include {{.SoongNinjaFile}}
build {{.CombinedNinjaFile}}: phony {{.SoongNinjaFile}}
`))
```

该文件的生成过程在kati.go  
cmd.Path == prebuilts/build-tools/linux-x86/bin/ckati  
cmd.Args== [prebuilts/build-tools/linux-x86/bin/ckati --ninja --ninja_dir=out  
--ninja_suffix=-aosp_arm --regen --ignore_optional_include=out/%.P --detect_android_echo  
--color_warnings --gen_all_targets -f build/core/main.mk --use_find_emulator BUILDING_WITH_NINJA=true  
SOONG_ANDROID_MK=out/soong/Android-aosp_arm.mk SOONG_MAKEVARS_MK=out/soong/make_vars-aosp_arm.mk]  

所以，也就是ckati 将makefile生成了ninjia文件。  
























build/soong/ui/build/config.go  
```go
func (c *configImpl) KatiNinjaFile() string {
	return filepath.Join(c.OutDir(), "build"+c.KatiSuffix()+".ninja")
}

func (c *configImpl) SoongNinjaFile() string {
	return filepath.Join(c.SoongOutDir(), "build.ninja")
}
```
所以，KatiNinjaFile文件的生成就直接搜索哪里用到的了这个函数。  
build/soong/ui/build/kati.go  
```go
// genKatiSuffix creates a suffix for kati-generated files so that we can cache
// them based on their inputs. So this should encode all common changes to Kati
// inputs. Currently that includes the TARGET_PRODUCT, kati-processed command
// line arguments, and the directories specified by mm/mmm.
func genKatiSuffix(ctx Context, config Config) {
	katiSuffix := "-" + config.TargetProduct()
	if args := config.KatiArgs(); len(args) > 0 {
		katiSuffix += "-" + spaceSlashReplacer.Replace(strings.Join(args, "_"))
	}
	if oneShot, ok := config.Environment().Get("ONE_SHOT_MAKEFILE"); ok {
		katiSuffix += "-" + spaceSlashReplacer.Replace(oneShot)
	}

	// If the suffix is too long, replace it with a md5 hash and write a
	// file that contains the original suffix.
	if len(katiSuffix) > 64 {
		shortSuffix := "-" + fmt.Sprintf("%x", md5.Sum([]byte(katiSuffix)))
		config.SetKatiSuffix(shortSuffix)

		ctx.Verbosef("Kati ninja suffix too long: %q", katiSuffix)
		ctx.Verbosef("Replacing with: %q", shortSuffix)

		if err := ioutil.WriteFile(strings.TrimSuffix(config.KatiNinjaFile(), "ninja")+"suf", []byte(katiSuffix), 0777); err != nil {
			ctx.Println("Error writing suffix file:", err)
		}
	} else {
		config.SetKatiSuffix(katiSuffix)
	}
}
```

=======


>>>>>>> 5e22ea55ba01fab620370ad6ac5cced6571a69bc
out/build-aosp_arm.ninja is missing, regenerating...  


