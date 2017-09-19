# Bootstrap microfactory

## soong/soong_ui.bash
1. ### soong/cmd/microfactory/microfactory.go
    >rebuildMicrofactory(mybin, mysrc, &pkgMap)

    >mainPackage.Compile(intermediates, trimPath)

    >mainPackage.Link(output)
2. ### soong/cmd/soong_ui/main.go
    >soong/ui/build/build.go

***

`func Build(ctx Context, config Config, what int) {`

	`ctx.Verboseln("Starting build with args:", config.Arguments())`
	`ctx.Verboseln("Environment:", config.Environment().Environ())`

	`if inList("help", config.Arguments()) {`
		`cmd := exec.CommandContext(ctx.Context, "make", "-f", "build/core/help.mk")`
		`cmd.Env = config.Environment().Environ()`
		`cmd.Stdout = ctx.Stdout()`
		`cmd.Stderr = ctx.Stderr()`
		`if err := cmd.Run(); err != nil {`
			`ctx.Fatalln("Failed to run make:", err)`
		`}`
		`return`
	`}`

	`SetupOutDir(ctx, config)`

	`if what&BuildProductConfig != 0 {`
		`// Run make for product config`
		`runMakeProductConfig(ctx, config)`
	`}`

	`if what&BuildSoong != 0 {`
		`// Run Soong`
		`runSoongBootstrap(ctx, config)`
		`runSoong(ctx, config)`
	`}`

	`if what&BuildKati != 0 {`
		`// Run ckati`
		`runKati(ctx, config)`
	`}`

	`if what&BuildNinja != 0 {`
		`// Write combined ninja file`
		`createCombinedBuildNinjaFile(ctx, config)`

		`// Run ninja`
		`runNinja(ctx, config)`
	`}`
***



# soong_ui
