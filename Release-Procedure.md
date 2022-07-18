Assume up-to-date local clones of alongside one another.

1. Verify main branch green: [![build](https://github.com/mlin/iitj/actions/workflows/build.yml/badge.svg?branch=main)](https://github.com/mlin/iitj/actions/workflows/build.yml)
2. Verify local clones of `iitj` and `iitj.wiki` are up-to-date
3. `IITJ_VERSION=X.Y.Z`
2. `git tag v$IITJ_VERSION && git push origin main --tags`
3. `rm -rf build; gradle publish`
4. ```
   pushd ../iitj.wiki
   cp -r ../iitj/build/mvn-repo/net/mlin/iitj/$IITJ_VERSION mvn-repo/net/mlin/iitj/
   git add mvn-repo/net/mlin/iitj/$IITJ_VERSION
   git commit "$IITJ_VERSION"
   popd
   ```
