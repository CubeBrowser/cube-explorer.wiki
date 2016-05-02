# 2016-05-03

Wrap-up; no actual meeting.  Outstanding actions:

  * Continuum: Update HoloViews site to announce GeoViews and point to it, for anyone with geo-related applications
  * Continuum: Release HoloViews 1.5
  * Continuum: Release GeoViews 1.0
  * Met: Retire CubeBrowser when appropriate.
  * Jean-Luc: Document how to build and deploy the documentation manually, making it easier to do so if necessary
  * Continuum: Do what we can for now to make launching dashboards less awkward, and file an issue with the appropriate project for anything that's still painful
  * Continuum: Make colorbars visible by default, though of course they can then be turned off
  * Continuum: Provide overview documentation for getting started with with cube browser as a developer - what should people read to get started?
  * Philipp: Provide an index to the current notebook examples, plus a wiki page of known issues with brief explanations (mostly just linking to github issues)
  * Philipp: Open a github issue outlining the key performance-limiting steps for cube data, so that we can evaluate which ones of them will be issues in practice that we need to optimize for.
  * Jean-Luc: Add documentation for how to add a new HoloViews element
  * Met: Use the repo's wiki to create a template for a user story
  * Jean-Luc: Add an item for deciding on how to set library defaults to Open Design Decisions wiki page
  * Jean-Luc: Make a simple test case to file as an issue with the nbagg team, if that's feasible; Mark has a contact there who may be able to push it forward outside of the scope of this project
  * Jean-Luc: Get dashboard example running on JupyterHub

Future directions to discuss:

  * Lots of work to do on dashboards and deployment -- make it work smoothly, deliver them independently of notebooks, etc.
  * Optimization: identify bottlenecks across and between projects and address them
  * Additional interactivity: More direct (widget-based) control over colormaps/normalization/ranges from within the plotting interface
  * Support for nbagg: work with the nbagg team to improve layouts/boxes to allow improved interactivity
  * Add server-side downsampling, once nbagg is usable
  * Add Bokeh support for all geo elements (initially only in Web Mercator, due to Bokeh limitations), to allow for more interactive applications
  * Provide more extensive documentation, both for new users and for building custom extensions
  * Implement volumetric plots using threejs (already prototyped for other projects; not yet part of HoloViews)
  * Add projection support to all HoloViews Elements, to allow seamless overlay of any HoloViews and GeoViews elements


# 2016-04-29

Attendees: Mark Hedley (Met); Jim, Jean-Luc, Philipp (Continuum)

1. Agenda:

  * Summary of progress on sprint
  * Review priority items for remainder of project

2. Sprint summary

  * Mark: Sprint was very successful; they had good involvement both
    locally and from partners, and really got their heads around the
    system and its potential.
  * They've worked out a good 6-week and 3-month plan:
      - making good examples
      - setting up a web site under the cube browser name to showcase it
      - working on deployment issues (setting up notebook sharing, etc.)
      - building up to an announcment that it's ready for use in their community     
  * [x] **ACTION Jean-Luc**: Document the
    [setup of JupyterHub](https://github.com/CubeBrowser/cube-explorer/wiki/Setting-up-JupyterHub)
    as an example, including authentication (currently using Oauth, also
    interested in options that would work without GitHub accounts)

3. Remaining priority items:

  * Jim estimated that 11.5 hours would remain after this meeting,
    though Ryan is the definitive source for hours calculations
  * In that time, it is crucial to make a 1.0 release of GeoViews and
    a 1.5 release of HoloViews, which will be the formal deliverables
    from this project.
  * [x] **ACTION Jim**: Go through the minutes and chase up any small
    items and make a list of any big remaining ones.
  * Further expenditure of hours now requires Mark's approval; having Met
    Office file issues or make comments doesn't necessarily mean that
    we should use up the hours on those particular tasks -- instead we
    need to get back to them for approval if it will take more than a
    few minutes.
  * [ ] **ACTION Continuum**: Update HoloViews site to announce
    GeoViews and point to it, for anyone with geo-related applications
  * [ ] **ACTION Continuum**: Release HoloViews 1.5
  * [ ] **ACTION Continuum**: Release GeoViews 1.0

# 2016-04-19

Attendees: Mark Hedley, Corinne Bosley, Bill Little, Richard Hattersley (Met); Jim, Jean-Luc, Philipp, Ryan (Continuum)

1. Agenda:

  - Update on sprint progress (Mark)
  - Naming/hosting issues (Mark)

2. Sprint progress:
  - Everyone's gotten everything running smoothly, after a few snags
  - Will need to provide a good way to make everything easily installable, when released (based on conda, presumably!)
  - Lots of new issues filed, but old ones retired -- everyone's getting down to work.

3. Project name, packages, and hosting
  - Based on extensive discussions yesterday, cube support will move from `holocube` into HoloViews itself, similar to the current Pandas support and planned xarray support (https://github.com/CubeBrowser/cube-explorer/issues/68)
  - The remaining contents of `holocube` are geographical in nature, and will move to a new `geoviews` package, with the github repo and the conda/pip packages sharing that name (https://github.com/CubeBrowser/cube-explorer/issues/41)
  - `geoviews` could live either in SciTools or at IOAM with holoviews.  For now it seems to make the most sense to pair it with holoviews, both because of the documentation (notebook publishing) infrastructure it uses, and because of expected future support for Bokeh-based geographic plotting.
  - [x] **ACTION Continuum**: Move repo from CubeBrowser organization to IOAM, and retire CubeBrowser.
  - [ ] **ACTION Met**: Retire CubeBrowser when appropriate.
  - Mark will probably create a cube-browser site within SciTools to host notebooks, dashboards, etc. -- high-level, very Met-specific work built on GeoViews and the new cube support in HoloViews.

5. AOB
  - [x] **ACTION Jim**: Jim to check into nbpresent and get Mark some info
  - [x] **ACTION Ryan**: Send out summary of remaining hours. 
  - Next meeting: 29 April (expecting to skip Tuesday's)

# 2016-04-12

Attendees: Mark, Bill (Met); Jim, Jean-Luc, Philipp, Ryan (Continuum)

1. Agenda:

  * Action items review (Jim)
  * Waffle board review (Jim)
  * Dashboard demo (Philipp)
  * Review priority items for 0.1.0
  * AOB

2. Action items review

  Newly completed:
  * Jean-Luc: Added wiki page for key design decisions, https://github.com/CubeBrowser/cube-explorer/wiki/Open-Design-Decisions
  * Mark brought up issue found for pcolormesh in cartopy - Philipp believes this has been fixed
  * [x] **ACTION Philipp**: Check pcolormesh issue in holocube and close it if appropriate

  Still in progress:
  * Jean-Luc: 3-4 examples of providing default colormaps for certain plot types
    * Philipp showed example of colormap in colocated pair notebook
    * Mark has discussed internally with Philip and Niall about having inside cube-browser a standard set of naming conventions and extents/ranges - would like two examples of implementing in project
    * [ ] **ACTION Jean-Luc**: Add an item for deciding on how to set library defaults to Open Design Decisions wiki page
    * Default behavior for data values outside of a manually set colormap range is to clip
    * Mark wants to have initial defaults for cube-browser and users can override if necessary
  * Philipp: Issue with projection not being correctly inferred for multi-plot layouts
  * Philipp: nbagg issues - cuts off colorbars, etc. because of bounding box issues
    * Mark says nbagg support is a "nice to have", not required for this phase
    * [ ] **ACTION Jean-Luc**: Make a simple test case to file as an issue with the nbagg team, if that's feasible; Mark has a contact there who may be able to push it forward outside of the scope of this project
  * Jim: Overview documentation for getting started with cube-browser
    * Jean-Luc has a PR setting up sphinx for documentation
    * Jim has an initial sketch of overview docs to put in after that
    * Docs will be hosted on a separate repo in the CubeBrowser organization, to avoid bloating the main code repo
    * Docs infrastructure is based on the notebook building and testing code from IOAM, to allow automated regression testing
    * Issue: How to run the actual build and deploy jobs?  IOAM uses a privately-funded cloud server running a buildbot, but for now the Met could just launch build/deploy jobs manually
    * * [ ] **ACTION Jean-Luc**: Document how to build and deploy the documentation manually, making it easier to do so if necessary
  * Mark: Set up 1500 UTC, 0900 CST meeting for April 29
  * Philipp: Dashboards (discussed below)

3. Waffle board review

  * Brought naming issue to Mark's attention; reviewing other tasks postponed due to time constraints.
  * [x] **ACTION Mark**: Decide on package name so that Continuum can make the necessary changes

4. Dashboard demo (Philipp)

  * [x] **ACTION Philipp**: Send notebook with dashboard example to Met with instructions for installing Jupyter extensions
  * Philipp also worked on dynamically creating images for display when needed and in improvements in throttling behavior
  * Need to think of best way to use `Run all` for dashboards, possibly automate to make cleaner switch from notebook to dashboard.  The current approach is fine for now, but we'll need a good way to send someone a notebook and have them be able to view it as a dashboard, and this will eventually be a high priority
  * It's possible to link directly to dashboard view by adding to URL, but this is less crucial, since they want to send files, not pointers
  * [ ] **ACTION Continuum**: Do what we can for now to make launching dashboards less awkward, and file an issue with the appropriate project for anything that's still painful
  * [ ] **ACTION Jean-Luc**: Get dashboard example running on JupyterHub

5. Review priority items for 0.1.0

6. All other business

  * Aim to have API no longer in flux to support a major release by end of project
  * Can we make conda recipes available on conda-forge? Philip (Met) is involved with conda-forge, and it may be helpful.  For now all packages used have their own recipes within their github repos, but if we also publish them to conda-forge we can have the packages built automatically
  * [x] **ACTION Jim:** File issue suggesting publishing on conda-forge. (#73)
  * Don't need conda packages to be provided before the sprint; everyone involved is a developer and can work through minor technical issues with using pip and github repos.


# 2016-04-05

Attendees: Mark (Met); Jim, Jean-Luc, Philipp, Ryan (Continuum)

1. Agenda:

  * Action items review (Jim)
  * Waffle board review (Jim)
  * Co-located cube demo (Jean-Luc)
  * Review requirements for version to be in place before the upcoming sprint (Ryan, Mark)
  * Dashboard demo (Philipp)
  * AOB

2. Action items review -- 2 currently outstanding:

  * Philipp: create issue as an overview and prioritization of the key performance-limiting steps
  * Jean-Luc/Jim: Documentation

3. Waffle board review

  * `Discussion` column is for blocked items that need feedback from Met; now renamed to `Blocked`
  * **PR #28** OK to merge
  * **Issue #19** moved to Discussion
  * **Issue #33** being worked
  * **Issue #9** needs more thought by Jim
  * **Issue #13** moved to In Progress - linked to PR #28
  * **Issue #35** moved to Discussion
  * **Issue #24** assigned to Philipp and moved to Ready
        
4. Jean-Luc demo of colocated cube (**PR #37**)

  * [x] **ACTION Continuum**: Jean-Luc schedule time with Mark on Gitter to select subsets of data to focus on in the notebook
  * **Question:** Does Met want tab completion for cubes available in a notebook, which would work if we use a Layout to hold an index to our cubes, or would they rather just use standard dictionaries?  
    **Answer:** Not yet clear; probably best to show both ways and let us decide
  * [x] **ACTION Continuum**: Put together and maintain a list of key design decisions (with pros/cons) on the Wiki that we can visit during the upcoming sprint, getting feedback from a larger group so that we can be more certain of our choices.  (https://github.com/CubeBrowser/cube-explorer/wiki/Open-Desig
n-Decisions)
  * **Question:** What should happen for data cubes that have no name declared, many of which seem not to have any meaningful data?  
    **Answer:** We expect to guide users into fixing the cubes before supplying them to the cube-browser, adding information like names wherever needed.
  * **Question:** Given that many of the names in the sample cubes have fairly long and unwieldy names, is it important to provide an alias/shorthand system, partially to simplify the notebook code but more importantly to avoid formatting issues when objects are labeled with these names in the notebook?  
    **Answer:** For now, let's leave data cube names exactly as they are declared in the cube, including underscores, etc., so that they unambiguously refer to the specific quantities declared.  We can revisit this issue later, perhaps in the context of exporting visualizations for external use.
  * **Issue:** There are a lot of conventions that people generally follow for expected ranges, plot types, colormaps, etc.  HoloViews has extensive support for defining such defaults, but we'll need examples of how to do it to see if the existing support is sufficient for this work.
  * [x] **ACTION Continuum**: Come up with 3-4 examples of providing default colormaps for certain plot types, providing expected ranges of certain dimensions, etc.
  * **Issue:** Current notebooks show warped plots, probably because the coastlines are declared in a different projection than data on which they are overlaid.  
  * [x] **ACTION Philipp**: Declare GeoFeature to be an annotation, to see if that's sufficient for plots to be shown in their native (typically rectangularly shaped) projection.  If that takes care of everything, great; otherwise file an issue asking Mark for sample code for extracting and applying the native projection.
  * [ ] **ACTION Continuum**: Make colorbars visible by default, though of course they can then be turned off
  * [x] **ACTION Continuum**: Investigate making `nbagg` the default Matplotlib backend to provide interactivity.  In other projects requiring interactivity, we have used Bokeh because it provides much more powerful capabilities, but nbagg should provide at least some interactivity in a way compatible with cartopy.  nbagg is already supported by adding `%output backend='matplotlib:nbagg'` after `hv.notebook_extension()` in any notebook; e.g. try it on `Introduction.ipynb` in the holoviews distribution.  Issues:
    1. Though the plot sizing looks fine for Introduction.ipynb, when tried today with a GeoFeature from the co-located cube example, the plot was very small with a lot of whitespace around it.
    2. The "Figure 1" bar across the top is distracting; is there a way to remove that?
    3. Not sure if the toolbar can be moved to be vertical along the left or right side, to be less distracting?

5. Discuss MVP requirements for the 0.1.0 version:

  * [ ] **ACTION Continuum:** Provide overview documentation for getting started with with cube browser as a developer - what should people read to get started?
  * [ ] **ACTION Philipp:** Provide an index to the current notebook examples, plus a wiki page of known issues with brief explanations (mostly just linking to github issues)
  * Users will be involved - thinking about plot types and how to lay out plots
  * [x] **ACTION Mark:** Schedule 1.5-2 hour call on Friday Apr. 29 to wrap up the sprint, to include users in prioritization process (see below)

6. Philipp demo of using widgets to control subsequent content and Dynamic Dashboards

  * To make adding widgets easier, Philipp created a new package paramnb (https://github.com/ioam/paramnb) encapsulating code developed in a previous project to provide Jupyter widgets for param.Parameterized objects and adding control over blocking execution of subsequent cells until widgets have been set by the user in this cell.
  * Philipp demoed how to use paramnb to set up widgets in a notebook to select a dataset and to select specific items to plot from within that dataset
  * Philipp demoed how to launch a Dynamic Dashboard based on that notebook, and how to rearrange the cells on screen to make a useful layout
  * Jean-Luc suggested that if we're using a Parameterized object primarily to hold parameter values that will be used in separate code, we can do that more cleanly by having the paramnb's code cell complete its execution and pass control to the next code cell (which can then read parameter values from that object), rather than suggesting that users embed their code into a callback function in the same cell.  Philipp agreed that this approach would be both simpler for users to code and will let them arrange the widgets on the page more naturally (with less wasted whitespace).
  * [x] **ACTION: Philipp:**  send out a notebook to all of us to try out as a dashboard test case, including:
    1. A conda environment attached as metadata
    2. Short explanation of how to recreate that environment locally
    3. Instructions for how to launch the notebook as a dashboard
  * [x] **ACTION: All:** Once notebook to run as a dashboard has been received, try it out and file issues about rough edges or ideas for how to use such dashboards in the project

7. All other business

  * [x] **ACTION Jim:** Give Mark instructions about how to tag items as required for the sprint.  Instructions: In either waffle.io or the Github interface, just click on "Milestone" and select `0.1.0` (the version number I arbitrarily selected for this sprint) or `Post-v0.1.0`. `0.1.0` thus means "before this sprint starts (if possible)", and `Post-v0.1.0` means "not sure when we'll get to this, but certainly not until the sprint is over".  If you want, you can create another milestone `Someday` to hold things that you don't expect to be in this phase at all, but still want to keep track of.
  * [x] **ACTION Mark:** Label all items on the waffle board to be labeled as either `0.1.0`, `Post-v0.1.0`, or possibly `Someday`.
  * At the end of the sprint, we'll do the same task again, but now sorting into "in this phase (if possible)" (e.g. `0.2.0`) and "for a future phase" (`Post-v0.2.0').
  * [x] **ACTION Jean-Luc:** Add an issue specifically about greatly improving the speed of scrubbing through slider widgets with dynamic maps when the underlying data fetching or plot drawing is slow -- need to make a quick fix before the sprint, whether that means to add throttling to discard events before the last one, or else to rely on an update button.  May need to try out both approaches during the sprint and get user feedback, if there's no clear winner beforehand. (Now issue #39.)
  * [x] **ACTION Ryan:** Make a summary of hours spent and remaining in time for the 29 April re-prioritization meeting, to help us be realistic about how much work can be scheduled during the rest of this phase.


# 2016-03-31

Attendees: Mark, Niall (Met); Jim, Jean-Luc, Philipp, Ryan, Matt H. (Continuum)

1. Went over minutes from last meeting
   * Mark agreed that all items listed in section 2 have been addressed

2. Actions carried forward
   * Jean-Luc: documentation (not high priority yet)
   * Met: user story template

3. Jim reviewed new waffle.io board setup
   * Everyone generally happy with the interface, keeping track of tasks
   * Decided that items in `In Progress` should always be assigned to specific team members, either the person working on it (for issues) or the person needing to review it (for PRs).  Multiple people can be assigned, where appropriate.

4. Jean-Luc demoed notebook on JupyterHub that uses new datasets from the Met
   * Given that each notebook will use a gigabyte or so of the 4GB on the AWS node, it's likely to be usable by about 2-3 people simultaneously
   * Question: If you want to normalize data over a range of frames that could be extremely large (even if only showing a few frames from this set, in any given run), is there a way to query Iris for the maximum and minimum data values without having to load all of the data?
      * Feedback from Met - not currently.
      * In practice, users would typically provide fixed limits using their domain knowledge
      * [x] **ACTION: Jean-Luc**: Make example turn off the auto ranging, using an appropriate fixed range instead
   * [x] **ACTION: Jean-Luc**: Instead of having an explicit set of names mapping to possible data items, can this list be extracted from labels in the data itself, to make it simpler to explore a new dataset?
   * **Question Met**: Would like to add coastlines to data for each plot - how do I have a callback for this?
      * Jean-Luc showed using the * operator to overlay coastlines (or any other plot item) on plot
      * Jim asked how one would make the coastlines thicker, and Philipp answered that it should just be a plot option, but that part of the GeoFeature interface hasn't been completed yet
   * **Met feedback**: Cube coordinates have information about their "native" projection, so usually one would ask them what that is to create an initial default
      * Plots usually come out as a square if they are in the native projection
   * Jean-Luc and Philipp asked about the issue of guessing bounds, and the Met indicated that there was internal controversy around it, so we should postpone addressing that for now
   * Showing new frames as widgets were adjusted was slow and laggy; will need to focus on avoiding creation of unused objects for large data sets only sparsely utilised
   * **Met feedback**: We'll need to evaluate this functionality and be able to identify where capabilities are falling short.  Continuum: github issues interface should work well, along with the waffle board
   * [x] **ACTION: Philipp**: Create an issue and assign it to Mark, asking whether Iris cubes have ability to declare ranges as metadata that HoloViews can then discover

5. Went over the specific issues on the waffle.io board:
   * Issue #3 - close out, can reopen if needed
   * Issue #7 - close out when notebook is pushed
   * Issue #19 - discussion
      * **Met feedback**: OK to leave as is because there are very clear and specific costs but only broad and generic benefits identified so far
      * Can we just assume that .data on a holocube will return a cube? Will come back and discuss offline.
   * Four PRs (#30, #28, #25, #27) for Jean-Luc to review and merge
      * Philipp had questions about tick options - don't worry about this right now, file an issue about it

6. Matt H. asked for feedback on current status
   * Mark happy we're making a lot of good progress
   * Mark has a two-week period where he can get access to resource on his end, would like to get some time working together to create some clear, compelling demonstrations
      * Apr. 18 - 29 targeted time for getting Met developers and Continuum working together
      * Focused on user experience, especially for those with less Python expertise
   * Can we get key functionality in place before that point to set it up?
   * Can we have Philipp visit for a week if possible, and Jean-Luc join for the first couple of days then for a couple of days in the next week, while answering some questions remotely as they come up?

7. Jim discussed his action about transforming notebooks into shareable documents (on Wiki page)
   * Question: how important is making demos for "the public" as an initial use case?  Answer: for now let's put that aside, and focus on teams of collaborating researchers (which should greatly simplify security concerns)
   * For now, we'll focus on a linear notebook flow as the first pass (requirement #1)
   * More ambitious transformations a la nbpresent are out of scope for this phase of the project
   * **Met feedback**: Static approaches A and B should cover most of our needs; static option C can be postponed until some future project focused on generating public-visible content
   * For the dynamic approaches, before discussing them we inserted a new option at the front: sharing notebooks directly (option A)
   * Dynamic option A will be the default approach, where one can either attach the conda environment to the notebook, or just us a shared environment with similar packages and using shared data sources, so that anyone can run each other's notebooks
   * Dynamic option B, JupyterHub, will be useful for collaborators not on the same filesystem, especially if we can eventually get JupyterHub installed on the same servers as the data stores -- then people can work remotely without ever needing to send the data over a network, only the resulting plots and images
   * For both dynamic options A and B, we do need some basic widgets for easier up-front parameter setting (file/path selection, dataset choices, etc.), so that even if code cells are not hidden, recipients of notebooks can ignore the code and just follow what the widgets have been set up to do.
   * For dynamic option C, it would be great to have a quick prototype demonstrating some of the possible functionality *before* investing significant time in supporting it.  The dashboard approach could be very useful, but we don't want supporting it to distract from getting the key technical components and basic user workflows in place and fully vetted as being usable
   * [x] **ACTION Philipp**: Put together demo for dashboards just to show possibilities, both for the simplest "just add a few widgets" approach, plus a more ambitious dashboard layout
   * Dynamic option C, Jupyter Dynamic Dashboards
   * Question from Jean-Luc: How important is it to use remote data sources, given that they have been unreliable and problematic so far? Answer from the Met: not currently on the critical path; it's ok to keep showing examples based on a local file
   * Question from Philipp: How big can the data get?  Answer from Mark: Can be extremly large (e.g. 500-700GB)  With that in mind, how the data is organized and access is likely to be important
   * [ ] **ACTION Philipp:** Open a github issue outlining the key performance-limiting steps for cube data, so that we can evaluate which ones of them will be issues in practice that we need to optimize for.

# 2016-03-22

The meeting was cancelled this week, but we'll still go over progress here.

1. Remaining outstanding actions from previous meetings:
   * Jean-Luc: create documentation for how add a new HoloViews element, both in general and specifically for geo applications [in progress]
   * The Met: Use the repo's wiki to create a template for a user story
   * Jim: Investigate options for making dashboard-like interfaces, whether based on notebooks or separately using HTML, and prepare a summary to discuss with the Met. [should be ready for next meeting]
    
2. All other previously outstanding actions have been addressed and marked completed:
   * Mark: Review the current PR and merge it
   * Philipp: Create an issue about providing clearer a way to access the underlying cube
   * Philipp: Post issue to cube-explorer around turning time int to datetime string
   * Mark: Upload new data set to the SFTP site
   * Jim: Move the Wiki to the main site instead of Continuum fork
   * Jean-Luc: Follow up with Mark on repository access
   * Jim: Set up Waffle.io for prioritizing issues
   * Jean-Luc,Mark: follow up on Gitter to resolve issue with Iris for Python 3.5
   * Philipp: Mine proposals 1-3 for data storage for any functionality that will not be addressed by the new proposal 4
   * Met: Make new dataset available, whether online or via a USB stick through the mail
   * Met: Provide Continuum permission to set up Travis and edit Wiki for main repository
   * Continuum: Set up Travis CI at both repositories to do continuous integration

3. The "waffle board" (aka kanban board or issue board) at https://waffle.io/CubeBrowser/cube-explorer (also linked from the "ready" badge at https://github.com/CubeBrowser/cube-explorer) now lists our current tasks in priority order, including items that are:
    * Done (issues closed in the past week)
    * In Progress (which should each be assigned to a specific person who is working on it)
    * Ready (available to work on, either by anyone or by a specific person)
    * on a Wishlist (longer-term projects, not expected to be addressed fully soon)

    Within each category, the items on top are meant to be top priority, at least for that person.  Anyone should be able to see what our current priorities are, and those with admin access should be able to drag the issues around to re-categorize or re-prioritize them.  We'll go over these (and previous minutes) at the start of each meeting now.  If you look over these issues you should be able to get a good sense of what we're working on and which things are waiting on something before progress can be made (which is usually clear when looking at the last comment on any of the issues In Progress).


# 2016-03-15

Attendees: Mark, Phillip (Met); Jim, Jean-Luc, Philipp, Ryan (Continuum)

Agenda:

* Philipp to demonstrate user interactions
* Mark wants to discuss thoughts around building UIs, what would Continuum need to drive discussions around this?
  * Philipp thinking about leveraging Jupyter dashboards potentially (though it's a work in progress)
* Review actions from previous meetings
* Review github issues (starting next meeting)

Minutes:

1. Philipp update
  * Philipp's PR shows a clean way to integrate cubes as data sources in HoloViews
  * This support has been merged into HoloViews
  * PR is ready to be merged in cube-explorer after review
  * We are now running off Iris and HoloViews master
  * Once PR is merged in, Jean-Luc will make another with doc updates
  * [x] **ACTION Mark:** Review the current PR and merge it
  * Cube browser consists of specific support for cubes as datatypes, plus a collection of projection-aware HoloViews Elements; rest of functionality is provided directly by HoloViews
  * Philipp showed demo for new user-level capabilities:
    * Iris cubes now work as a data source
    * For plotting on geographic axes, special geo-aware HoloViews Elements are required
    * Once data has been sampled or reduced down to non-geographic coordinates (e.g. average UK temperature), can now simply use any existing HoloViews element (e.g. Curve)
    * Usually will use Iris operations to do such sampling and reducing, before visualizing
    * Can use all HoloViews styling options, etc. on geo and non-geo Elements
    * Can "slice and dice" data in any way you like and easily plot
    * Need to revisit naming conventions (maybe set ```cube.data.cube = cube.data``` for clarity)?
    * [x] **ACTION Philipp:** Create an issue about providing clearer a way to access the underlying cube
  * Philipp showed example of dashboard layout of notebook
    * Based on jupyter-incubator/dashboards, but could be extended with either jupyter-incubator/declarativewidgets or regular ipywidgets to allow parameterizing notebooks without writing code.
    * [x] **ACTION Jim:** Investigate options for making dashboard-like interfaces, whether based on notebooks or separately using HTML, and prepare a summary to discuss with the Met.
2. Mark question - how to track small issues/requests?
  * Answer: by default, file an issue at the cube-explorer's github site, so that we can keep track of them and prioritize them
  * It may also be appropriate to file an issue at the HoloViews github site, if the issue is general and there's a clear change or fix that's appropriate to make in the underlying holoviews code
  * [x] **ACTION Philipp:** Post issue to cube-explorer around turning time int to datetime string
3. For future meetings, we'll plan to take a little time to review outstanding github issues and prioritize
4. [x] **ACTION Mark:** Upload new data set to the SFTP site
5. Next steps:
  * Jean-Luc to work with new data sets for new examples
  * Philipp work on cleaning up his prototypes and starting on GitHub issues
  * Demonstrate using Waffle.io for prioritizing GitHub issues
  * Continuum to provide the UI interface recommendations
  * Renaming proposal: HoloCube class with ```.cube``` alias to get ```.data```
  * [x] **ACTION Jim:** Move the Wiki to the main site instead of Continuum fork
  * [x] **ACTION Jean-Luc:** Follow up with Mark on repository access
  * [x] **ACTION Jim:** Set up Waffle.io for prioritizing issues

# 2016-03-08

Attendees: Mark (Met); Jim, Jean-Luc, Philipp, Ryan (Continuum)

1. Travis CI is nearly set up; see PR
    * Nose tests running
    * Coverage via Coveralls
    * Build fails for Python 3.5 due to issue with Iris
    * [x] **ACTION Jean-Luc and Mark:** follow up on Gitter to resolve issue
2. Iris PR from Philipp has been merged, JupyterHub updated with latest
3. Building on the three proposals in https://github.com/ContinuumIO/cube-explorer/wiki/Relationship-between-libraries ,
the Continuum team has worked out a fourth way that seems the most feasible: allow cubes to be just another data storage format, supported just as well as others (Pandas dataframes, etc.). This will allow cubes to be used in any HoloViews element where that makes sense, with no additional custom coding except when support for projections is required. Geo/cartopy-specific Elements can be added for plots that require such projection support, and only the projection-related code will need to be specified in their implementation.  We agreed to move forward with this implementation.
    * [x] **ACTION Philipp:** Mine proposals 1-3 for any functionality that will not be addressed by proposal 4, filing issues describing each item so that we can decide whether to address it later.
4. Meanwhile, we should work out a complete story of how a geographic data user would use this approach.  We agreed that there are three "modes" that a notebook could support:
   - Mode 1. A standard notebook, where users are expected to edit code cells to get things done
   - Mode 2. A notebook with widgets, such that a certain set of common operations can be performed on data without editing the code, but access to the code cells remains available for anyone who wants to, and
   - Mode 3. What looks like a normal web page, with widgets and no code, where users can only do the specific manipulations provided to them.
   The idea is that one first develops proofs of concept in mode 1, then makes common tasks easier to do with a click for mode 2, and eventually (or for some users) access to the code is no longer needed or desirable.  We'll work out an example of this approach in parallel with the underlying library development
5. Mark added issue #9 to repo that shows user story of data explorer starting with data files
    * [x] **ACTION Met:** make the corresponding data available, whether online or via a USB stick through the mail
    * [x] **ACTION Ryan:** Check with IT about secure FTP server for Mark to pass us more data
6. Deliverables: We should be working towards both having a good set of example stories and associated notebooks in modes 1-3, along with a usable underlying library, by April [early or late April]?
7. Previous action item review:
    * Need to finish Travis setup (still need to add flake8); Jean-Luc to submit PR to Met Office and the Met will need to approve it
    * Still need to add documentation
    * Decide on naming issues, at least provisionally, so that the open PR can be applied


# 2016-03-01

Attendees: Mark, Philip (Met); Jim, Jean-Luc, Philipp, Ryan (Continuum)

Additional agenda item: Mark wants to talk about extending the user stories and having multiple inputs

1. Review action items
    * Resurrecting the original notebook no longer relevant; should consider done
    * Setting up Travis will occur as soon as permission granted; Continuum has authority only to set up on our fork
    * [x] **ACTION Met:** Provide Continuum permission to set up Travis and edit Wiki for main repository
    * [x] **ACTION Continuum:** Investigate checkboxes in Wiki
    * [x] **ACTION Continuum:** Investigate Github's template support for PRs -- can we use this for a user story template? Met agrees this is worth investigating.  [Jim/Jean-Luc: On investigation, there's only one template for all PRs or all issues; not clear how to have one just for user stories]

2. Jean-Luc update around testing
    * Need to add a travis.yml
    * Added a PR to main repository rather than against Continuum's repo as intended
    * Options: test only on main repo, or also on Continuum fork
    * [x] **ACTION Continuum:** Jean-Luc and Philipp to decide best way to set up testing

3. Philipp update around proposal document
    * Summarized the document <https://github.com/ContinuumIO/cube-explorer/wiki/Relationship-between-libraries> that he created about how the various libraries relate to each other
    * Discussion around how to reliably locate latitude and longitude axes, given that they can have different names
        * Answer from the Met: once it's clearly geo data, can simply ask for the x or y axes, as in `cube.coords(axis='x')`
        * [x] **ACTION Met:** Provide further guidance to Continuum around this issue if needed
    * Agreement that proposal 1 makes sense and represents what's been done in Philipp's current PR <https://github.com/CubeBrowser/cube-explorer/pull/5_>
    * [x] **ACTION Met**: Look at the proposal document and get back to Continuum with feedback
    * [x] **ACTION Continuum:** Philipp to add proposal 3, listing option to make cubes automatically display themselves using rich display types just as HoloViews objects do, in cases where that's feasible

4. New requests from Mark
    * Wants to start thinking about combining data multiple cubes at once into layouts and overlays
    * [x] **ACTION Mark:** Give Continuum a richer set of data for examples, allowing combination of cubes
    * Will need to describe multiple collections going together and how the figure should look (i.e. axes, data overlays, etc.)
    * Mark described a use case for colocation of data
    * Mark emphasizes that it's OK if we don't have a clever answer for every new use case, as long as we can clearly warn when things are being combined in unsupported ways

5. Misc
* [x] **ACTION Ryan:** Set up a phone-in solution alongside Hangouts for cases where there are technical difficulties
* [x] **ACTION Met:** Provide notes and proposals for naming conventions


# 2016-02-23

Neil joined call, Mark brought him up to speed

Jim went over action items and status updates:

1. Jean-Luc finished JupyterHub setup and has whitelist approach, just need access
    * Jean-Luc suggests using JupyterHub to show via screen share for weekly meetings, so that people can then easily try out *whatever has been demoed
    * Anaconda cloud at some point in next few months is expected to have live notebook support, so the JupyterHub solution may be temporary
    * Mark excited to get things “spread out” and get a lot of collaborators involved
    * There is a short README in share/ on JupyterHub server explaining how to share notebooks
1. Philipp submitted PR for proposal on how to structure things in general, how to wrap Iris cubes, and demonstrated this
    * Prototype notebook from last week contained code and examples interleaved
    * Had a dependency on a PR in HoloViews which has now been merged
    * Still has a dependency on a PR in Iris - not yet merged
    * This PR has holocube package (moved code from notebook) and notebook
        * Has questions that need discussion
    * Most of this week’s work was cleaning things up
    * Question around map tile display re. cartopy coordinate systems
        * Jim suggests we have entire object that contains the points be associated with a cartopy coordinate system object, rather than suggesting people pass points and coordinate separately to the Points object
        * Mark: Be careful about defaulting to coordinate systems, can lead to problems - should always require a coordinate system to accompany the data
    * Question: Can we detect order for latitude/longitude in a cube?
    * Using ‘groupby’ option to pull out realization and time so you can use slider to move in those dimensions
    * Current issues (listed in bottom of notebook)
        * Setting extents
        * Axes labels
        * Titles
        * Formatted dates
    * Demonstrated embed vs. live mode (also have full dynamic map mode, a 3rd option, but may not be required here since the Iris already handles data lazily)
    * Discussed focusing on things that don’t work well in Iris cubes - leveraging HoloViews for this
    * No strong thoughts around naming conventions for package - just make it easy to import (i.e. no spaces, hyphens, …)
    * Proposed to change GeoImage and GeoPoint to <geo package>.Image and <geo package>.Point

Next steps:

1. Mark: keep API interface as simple as possible (knock out some small things we know we want now, but don’t add a bunch to HoloViews interface)
    * Slicing, selection, aggregation
    * Use Wiki to show relations between Iris and HoloViews and recommendations for what to use
1. Put action items and notes in shareable place for all to see
1. [x] **ACTION Philipp:** continue documenting code and notebook
1. [ ] **ACTION Jean-Luc:** Add documentation for how to add a new HoloViews element
    * Create documentation on HoloViews website around general element
    * Create documentation on Cube Explorer for geo-specific element example that points to HoloViews documentation
1. [x] **ACTION Jim:** Check with Met Office about posting meeting minutes to repository Wiki



# 2016-02-16

Met Office: Mark, Philip, +? 

Continuum: Jean-Luc, Philipp, Jim, Ryan

1. After getting word that the Enterprise Notebook trial VM would be unsuitable due to lack of multiuser support, agreed that Continuum would set up a shared JupyterHub server, running on a cloud instance at up to $80/mo.

1. Philipp showed a prototype demonstrating Cartopy projections in HoloViews for the initial surface-temperature user story, but the coding interface is awkward at present.  We should be able to have something that works more transparently and easily than the current approach of explicitly pulling out a series of slices in user-level code, but it was not yet clear which limitations were inherent and which were merely to-do items.  We'll need more information to be able to decide whether to go forward with a particular way of wrapping the data.  

    * Mark suggested that for large data sets, we should put plotting call in a loop, each 2D slice is a cube, visualize it, then throw away each such cube after you’ve used it.  This approach is a close match to how DynamicMaps work, when cache is set to zero.

    * For reference, "realization" in the user story refers to a different possible forecast, e.g. based on differing random seeds in a model.

1. Philipp will raise a PR for an issue with Iris -- iris.plot.contourf() - does not allow passing in axis handle, which is required for it to fit in with the HoloViews approach (and in general, for people to be able to combine Iris plots with their own plotting elements).

1. Question from Jim: could e.g. the choice of projection be a dimension in the plot, to provide selection of projection type via a widget? Answer from Philipp: not easily; entire figure needs to be re-rendered when the projection changes, which normally requires re-running the cell.  Answer from Mark: unlikely use case; no problem if it's difficult.

1. All agreed to ignore the possible xarray (formerly xray) interface for now, focusing on Iris and numpy n-D gridded data formats, but we may revisit that eventually and extend to include xarray.


## Actions:

1. [x] **ACTION Jean-Luc:** Set up AWS instance and install JupyterHub, with assistance from Ryan.

1. [x] **ACTION Philipp:** Make a PR with commentary around his work on first user story, laying out options for data access, for Met Office feedback.  Clearly label which bits of any notebooks would eventually be in a library, and which would be user-level code examples.  E.g. in current notebooks, all class definitions would go into cube-explorer, not user notebooks.

1. [x] **ACTION Continuum:** Create a document (at least some bullet points on the cube-explorer wiki?) discussing overlap between the various libraries involved -- should some of the available functionality of some libraries be deprecated, with those operations more naturally/efficiently/effectively performed elsewhere?  It would be good to suggest best practice for when to use features from Cartopy and from HoloViews.




# 2016-02-09

Met Office: Mark, Philip

Continuum: Jean-Luc, Philipp, Jim, Ryan

1. We need a solution for sharing notebooks across the consortium, and if at all possible, the notebooks need to be backed by a live server, because of their expected reliance on dynamically queried data held elsewhere.  External services to consider include:
    * MyBinder: The Met has used previously; free, but notebooks disappear after a time
    * Anaconda Cloud: Live-server support not scheduled to go online for several more months

    Options for running our own server, e.g. on continuously running Amazon Web Services cloud server:
    * Trial VM for Anaconda Enterprise Notebook server
    * Full Anaconda Enterprise Notebook server (expensive!)
    * JupyterHub

    We'll need to consider partner institutions, long-term support, and potential migration at end of project.
Mark emphasized that we need to be able to run locally with no network connection, and Continuum clarified that the notebook server was only for the purposes of sharing results, and the actual notebooks will not depend on the notebook sharing server.  The trial VM might work, but probably the quickest path forward would be to set up JupyterHub on a trial basis.

1. As for the actual cube-explorer software, Philipp proposed wrapping external cube-like data as a general n-D gridded structure, akin to how we currently wrap external columnar data (Pandas, etc.).  This will nicely round out HoloViews, bringing it back to the n-D gridded data where it started, but this time supporting general-purpose external containers as well.  We discussed various tradeoffs and alternatives, and one big takeaway is that users will normally have spent a good deal of time thinking about the dimensions that they include in their cubes, and they will probably want to use direct indexing rather than querying to access that data where possible.

## Actions:

1. [x] **ACTION Continuum:** Look into the feasibility of setting up JupyterHub on AWS.

1. [x] **ACTION Continuum:** Give feedback on the details of the initial user story, noting areas where more information is needed to help us get started, so they can write a template that will help structure future user stories.

1. [x] **ACTION Continuum:** make a concrete proposal for how to wrap n-D gridded data, illustrating tradeoffs and decisions we need to make so that we can get feedback from the Met on architecture choices.


# 2016-01-27

Attending: Mark Hedley, Philip Elson, Jean-Luc Stevens, Philipp Rudiger, James Bednar, Ryan Renfrow

1. Brainstorming around how to start:
   - Development will be based around user stories.
   - The Met will develop some user stories initially
   - The Met will use those to create a template for consortium members to write their own stories

1. The Met Office has set up a GitHub project <https://github.com/CubeBrowser/cube-explorer>
   - [x] **ACTION The Met:** Make github issues for some initial small set of user stories, labelling them appropriately
   - [ ] **ACTION The Met:** Use the repo's wiki to create a template for a user story
   - There will probably be one issue for the draft story (or maybe a wiki page?), plus a separate issue for brainstorming and general
   - discussion
   - Each user story should point to specific data, perhaps illustrated in specific notebooks, to be concrete
   - Other issues will be raised (and tagged with an appropriate github label) for more speculative ideas that may someday turn into user stories
   - During the project, code will be developed in this repo first and then moved into other repos as necessary (Iris, HoloViews, etc.)
   - Long term this repo may end up being no more than a set of examples, but may also end up hosting a permanent "glue" package installable separately from Iris and HoloViews (depending primarily on the amount of code involved)

1. Workflow
   - Initially plan for Met Office to be in charge of merging pull requests into the main repo
   - Make sure this doesn’t slow Continuum down, let them know if we need merge power
   - Continuum will develop on a fork of the repository (now set up as <http://github.com/ContinuumIO/cube-explorer>) and submit PRs to <https://github.com/CubeBrowser/cube-explorer>
   - [x] **ACTION Continuum:** Set up Travis CI at both repositories to do continuous integration, including using flake8 to enforce PEP8 compliance for source-code formatting
   - [x] **ACTION Continuum:** See if Anaconda Cloud will fit our needs for notebook sharing, or whether some other service would be more suitable (e.g. binder?).  Quick static example with HoloViews using Anaconda cloud: https://anaconda.org/jlstevens/test/notebook
   - [x] **ACTION The Met:** resurrect the Met's example notebook environment from October, as a starting point, and pass on a pointer to it <https://github.com/pelson/iris-cube-nav>
   - For consortium members, will need an out-of-the-box installation solution for the software
      - `conda -c <channel> install <something>` , in general
      - We'll build conda packages on a regular but not continuous schedule, so that any release will be conda installable
      - For the first month we'll probably focus on directly using git, but once we have things worth spreading outside the immediate people involved, we'll focus more on distributing software via formal releases in conda
   - We'll use PRs for code review -- first Continuum will review internally, then Met Office will approve and apply the changes to the main repo.  PRs will usually include some sample notebooks allowing review.
   - To avoid having to pass around a lot of large data files, we'll use Iris's support for URI, local file, and OPeNDAP data sources, using publicly available data
   - We can also use two smaller data sources inside the SciTools <https://github.com/SciTools> repository
   - [x] **ACTION The Met:** Send pointers to them and examples of usage if possible
   - Continuum will discuss development on an open channel, keeping the Met in the loop rather than waiting until software is consider complete
   - [x] **ACTION Jean-Luc:** Send out instructions on setting up gitter for the git repo for use in such discussions

1. Possible large-scale architecture options, along with some of my own thoughts on suitability:
   1. Convert an Iris cube into a HoloViews object (no longer needing the original cube, at least not for plotting) -- easy to do and will provide full power of HoloViews for plotting, but unlikely to be feasible in general, since the Iris cube won't always have all the actual data within it, which could be quite large in any case
   2. Wrap a complete Iris cube inside a HoloViews Container -- could be difficult to exploit combinatorial expressiveness of HoloViews, unless we can closely mirror the internal structure of the cube within this container
   3. Support having HoloViews Elements store their actual data arrays (and some metadata) within a cube, and then build up a Container to collect such Elements in a way that matches a cube's structure -- requires changes to HoloViews that may seem very specific to one application, but perhaps we can express this support in a general way
   4. Some other approach, e.g. a hybrid between these.

1. We'll be guided by the initial user stories to make decisions about these options.
