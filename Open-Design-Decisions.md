This wiki page collects together all issues involving general design decisions that should be considered during the code sprint, including various naming issues. Each bullet point links to the relevant issue and includes a brief description of the decision that needs to be made.

For issues dealing with user experience, please visit the [[User experience and feedback]] page.

* *Naming this project* ([#41](https://github.com/CubeBrowser/cube-explorer/issues/41))

Currently, we are using the following names: *Cube Browser* (organization), *Cube Explorer* (repository name), *HoloCube* (package name)

The details of where these names are used is discussed in the issue and the issue lists five things that need naming (the project, organization, repository, import package and pip/conda package names). What names are chosen should depends on the intended purpose as well as technical issues such as what ``holocube`` offers in terms of linking Iris Cubes, cartopy and HoloViews.

There are a number of issues relating to normalization and normalization ranges:

* *Defining plotting normalization behavior for large datasets* ([#20](https://github.com/CubeBrowser/cube-explorer/issues/20))

This issue discusses the desired default normalization behaviour. One suggestion to consider by @marqh and @pelson is to add a 10% margin on the normalization range based on the values in the first frame. 

* *Units and dimensions* ([#35](https://github.com/CubeBrowser/cube-explorer/issues/35))

This issue suggests a library of dimensions presets with standardized names, units and ranges defined. This could offer a way to easily define normalization ranges. In addition, the user might be able to define their own set of dimension presets at the top of each notebook.

In addition, one proposal [Consider adding dimension ranges to iris Cube metadata](https://github.com/CubeBrowser/cube-explorer/issues/34) was rejected based on input from the Iris developers.

Other design issues:

* *Supporting slicing and indexing semantics* ([#12](https://github.com/CubeBrowser/cube-explorer/issues/12))

This issue is marked as an enhancement and the decision needs to be made whether ``__getitem__`` should be supported in a way that fits in well with the semantics used in HoloViews.