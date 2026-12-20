# Completion report: Configuration Space Visualization for Computer-Aided Geometric Design, December 2026

Grant proposal: https://github.com/FreeCAD/FPA-grant-proposals/issues/39 (Q2 2025, fixed goal, USD 500)

The funded goal is complete. The proposal's deliverable was a Python add-on that exports FreeCAD parts and assemblies to the input format of HIPAIR, the configuration-space program by Elisha Sacks and Leo Joskowicz. The add-on does that, and it also imports HIPAIR files and shows the exact configuration space inside FreeCAD, so HIPAIR itself is no longer needed to see the result.

- Repository: https://github.com/behollister/FreeCAD-HIPAIR-Addon (LGPL-2.1-or-later)
- First public release: [0.1.0](https://github.com/behollister/FreeCAD-HIPAIR-Addon/releases/tag/v0.1.0), December 20, 2026
- Documentation: the README and the [wiki](https://github.com/behollister/FreeCAD-HIPAIR-Addon/wiki)

## Major changes

Development took place in a private repository, to which Reqrefusion was invited in August 2025. The public repository starts from a clean snapshot at the release, so there are no public pull requests to list; the release notes and the [changelog](https://github.com/behollister/FreeCAD-HIPAIR-Addon/blob/main/CHANGELOG.md) record the changes. What the add-on does:

- **Export (the funded deliverable).** Writes a HIPAIR `.hip` file from the live FreeCAD document. *Export Validate…* first reports every edit that a HIPAIR file cannot express.
- **Import.** Builds a parametric assembly from a `.hip` file: Sketcher sketches, extrusions and one `App::Part` per part. The 25 HIPAIR example mechanisms are built in, and exporting them reproduces all 25.
- **Configuration space in FreeCAD.** *Show C-Space…* plots, for each pair of parts, which relative positions are free, in contact or blocked. The regions are bounded by exact contact curves, with no grid sampling. The plot updates live as parts are dragged, and the mechanism's motion can be played along it. The computation is a Python port of HIPAIR's geometry.
- **Building from scratch, walk-throughs and help.** Assemblies, parts, contact pairs and motion programs can be made inside FreeCAD without a file. Guided tours build mechanisms step by step, and the add-on has paged in-app help.
- **Tests and CI.** GitHub Actions runs the round-trip, validation and configuration-space checks under FreeCAD 1.1.1 on every push to `main` and on every pull request.

A journal article on the add-on, "Exact Configuration-Space Import, Export, and Visualization of Planar Part Pairs in FreeCAD", was accepted by *Computer-Aided Design and Applications* on December 14, 2026. Its acknowledgments credit this grant.

## Challenges

- **Time.** The proposal planned July to October 2025, later extended to January 2026. Teaching came first during the semesters, and my January 2026 plan to hand the remaining work to students did not work out, because no student with the needed experience joined. The work picked up again in June 2026, when I started using AI coding assistants, and was finished in December 2026.
- **AI coding assistants.** Much of the code was written with AI coding assistants (Anthropic's Claude models, GLM-5.2 and IBM Bob) under my direction and review. The README and the commit messages name them. Reqrefusion advised making sure they use up-to-date approaches: the add-on targets FreeCAD 1.1, and CI tests it against FreeCAD 1.1.1.
- **Licensing.** HIPAIR had no clear open-source license, which the review of this proposal raised in May 2025. Elisha Sacks gave permission on December 15, 2026 to release the Python port and HIPAIR's example files under the LGPL. The whole add-on is LGPL-2.1-or-later, and the port's files credit Sacks and Joskowicz.
- **HIPAIR's geometry.** HIPAIR computes contact exactly only for line segments and circular arcs, so many FreeCAD sketches cannot be exported as they are. The add-on samples Bézier, B-spline and involute gear curves to line segments within a tolerance the user sets, and *Export Validate…* reports anything else it cannot express.

## Should the rest of the project be reorganized?

The funded step was meant to be the exporter only. Viewing the configuration space was planned as later work, in a separate workbench and a separate proposal. That viewing is now part of the add-on, so that follow-on step is largely done. Two things from the original plan remain open: exact handling of curves other than lines and arcs (the add-on samples them for now), and whether any of this belongs in FreeCAD itself, for example alongside the Assembly workbench's joints. I would welcome a discussion of the second before proposing anything.

## Ready to continue?

The funded work is complete. I will keep maintaining the add-on in its public repository, with regular releases, and I plan to ask for a listing in the Addon Manager. Any further work, for the core or otherwise, would be a separate proposal.
