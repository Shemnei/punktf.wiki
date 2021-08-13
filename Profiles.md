Full `.json` file containing all properties with explanations:
```json5
{
	// OPT: Other profile which will be used as base for this one
	// Default: None
	"extends": "base_profile_name",

	// OPT: Variables for all `dotfiles`
	// Default: None
	"variables": {
		"RUSTC_PATH": "/usr/bin/rustc",
		"OS": "linux",
		//, ...
	}

	// OPT: Target path of config dir; used when no specific deploy_location was given
	// Default: `PUNKTF_TARGET`
	"target": "/home/demo/.config",

	// OPT: Hooks which are executed once before the deployment.
	// Default: None
	"pre_hooks": ["echo \"Foo\""],

	// OPT: Hooks which are executed once after the deployment.
	// Default: None
	"post_hooks": ["echo \"Bar\""],

	// `dotfiles` to be deployed
	"dotfiles": [
		{
			// Relative path in `dotfiles/`
			"path": "init.vim.win",

			// OPT: Alternative deploy target (PATH: used instead of `root` + `file`, ALIAS: `root` + (alias instead of `file`))
			// Default: None
			"target": {
                                // Alternative file name when deployed
				"Alias": "init.vim",
                                // New absolute path with file name
				// OR "Path": "/home/demo/test/init.vim",
			},

			// OPT: Custom variables for the specific file (same as above)
			// Default: None
			"variables": {
				//...
			},

			// OPT: Merge operation/kind (like: Ask, Keep, Overwrite)
			// Default: Overwrite
			"merge": "Overwrite",

			// OPT: Wether this file is a template or not (skips template actions (replace, ..) if not)
			// Default: true
			"template": false,

			// OPT: Higher priority `dotfile` is allowed to overwrite lower priority one
			// Default: None
			"priority": 2,
		}
		//, ...
	]
}
```

Yaml file:
```yaml
extends: base_profile_name
variables:
  - RUSTC_PATH: "/usr/bin/rustc"
  - OS: "linux"
target: "/home/demo/.config"
pre_hooks:
  - echo "Foo"
post_hooks:
  - echo "Bar"
dotfiles:
  - path: init.vim.win
    target:
      Alias: "init.vim"
    variables: []
    merge: Overwrite
    template: false
    priority: 2
```