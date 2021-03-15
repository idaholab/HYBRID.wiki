# Update RAVEN sub module

To update an existing RAVEN sub module included in the HYBRID repository, you first need to get the latest changed from the HYBRID. To do that, you can follow the instructions below.
- [Update HYBRID repository](Update_hybrid).

Once you have all the latest changes, you first need to update RAVEN using:
```
cd <path to your hybrid repository>/hybrid
git submodule update --recursive
cd raven
```

Once the latest changes are downloaded, you need to update RAVEN's dependencies and recompile it. For that you can follow the instructions here (under "Install latest changes"):
-  [Update RAVEN](https://github.com/idaholab/raven/wiki/Updating-and-testing-RAVEN/#install-latest-changes).
