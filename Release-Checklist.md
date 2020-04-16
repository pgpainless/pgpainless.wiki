1. Set the version in `version.gradle`. Don't forget to set `isSnapshot = false`
2. `export PGPAINLESS_VERSION=X.X.X`
3. create commit: `git commit -a -S -m "PGPainless $PGPAINLESS_VERSION"`
4. create signed tag: `git tag -s $PGPAINLESS_VERSION -m "PGPainless $PGPAINLESS_VERSION"`
5. clean the repository: `git clean -x -d -f`
6. release to maven central: `gradle publish publishToMavenLocal`
7. Generate javadoc: `gradle javadocAll`
8. Generate code coverage report: `gradle jacocoRootReport`
9. publish javadoc to /releases/X.X.X/
10. publish jacocoRootReport to /releases/X.X.X/
11. update /releases/latest link
12. start next snapshot by bumping version in `version.gradle` and setting `isSnapshot = true`
13. push to the repository: `git push && git push --tags`