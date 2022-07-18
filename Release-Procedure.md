Assume up-to-date local clones of alongside one another.

1. Verify main branch green: [![build](https://github.com/mlin/iitj/actions/workflows/build.yml/badge.svg?branch=main)](https://github.com/mlin/iitj/actions/workflows/build.yml)
2. Verify local clones of `iitj` and `iitj.wiki` are up-to-date
3. `IITJ_VERSION=X.Y.Z`
4. `git tag v$IITJ_VERSION && git push origin main --tags`
5. `rm -rf build; gradle publish`
6. Publish mvn-repo:
   ```
   pushd ../iitj.wiki
   cp -r ../iitj/build/mvn-repo/net/mlin/iitj/$IITJ_VERSION mvn-repo/net/mlin/iitj/
   git add mvn-repo/net/mlin/iitj/$IITJ_VERSION
   git commit -m $IITJ_VERSION
   git push origin
   popd
   ```
7. Publish docs:
   ```
   gradle docs
   cp -r build/docs/javadoc /tmp/iitj-${IITJ_VERSION}-docs
   git checkout gh-pages
   cp -r /tmp/iitj-${IITJ_VERSION}-docs javadoc/$IITJ_VERSION
   unlink javadoc/latest; ln -s $IITJ_VERSION javadoc/latest
   git add javadoc/$IITJ_VERSION javadoc/latest
   git commit -m $IITJ_VERSION
   git push origin gh-pages
   git checkout main
   ```
8. Create [GitHub Release](https://github.com/mlin/iitj/releases) with version-specific docs link