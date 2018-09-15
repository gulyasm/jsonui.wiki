## Requirements
 - github.com/mitchellh/gox
 - github.com/tcnksm/ghr

## Steps
1. Update CHANGELOG.md
2. Bump version in jsonui.go (see http://semver.org/)
3. Create tag (`git tag -a v1.0.1 -m 'version 1.0.1'`)
4. Push changes (`git push --tags`)
5. Check if travis passed (https://travis-ci.org/gulyasm/jsonui)
6. Create binaries (`gox -output 'dist/{{.Dir}}_{{.OS}}_{{.Arch}}'`)
7. Publish binaries (`ghr v0.1.0 dist/`)


Based on: [wuzz Release checklist](https://github.com/asciimoo/wuzz/wiki/Release-checklist)