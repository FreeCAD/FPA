## Summary of Activities - OCCT Liaison - October 2026

### Weekly OCCT Dev meeting

We've had weekly OCCT Dev meetings on 1, 8, 15, 22, and 29 November.

Among things that are discussed are PRs and issues brought forward by audience
members or me.  Hyarion gave a very interesting presentation about Laws for
geometry in OCCT, which is now under discussion or even planned.  Other topics
are seam edges, dealing with large PRs, the state of the art for kernels,
implicit models, release of OCCT 8.0.2 in collaboration with the FreeCAD
release, OCCT patches in MitCAD, planning, AI capabilities in CAD, CAM library
of OCCT.

### FreeCAD/OCCT release collaboration

FreeCAD had a problem that was reported several times with BRep files that
weren't parsed well, for example
[#34373](https://github.com/FreeCAD/FreeCAD/issues/34373).  Instead of fixing
it with a workaround in FreeCAD, we collaborated to solve it in OCCT, create a
new patch release for OCCT so that we could ship that OCCT with FreeCAD 26.3.

This collaboration between me, Dmitrii, and @oursland who worked on the Conda
side worked well and FreeCAD 26.3 has been released with OCCT 8.0.2.

The OCCT Liaison project is a long term project, but now the benefits of the
position and collaboration are more clear:

- I provided Dmitrii a list of PRs important to include,
- Dmitrii fixed various issues and created PRs,
- Dmitrii released [OCCT 8.0.2](https://github.com/Open-Cascade-SAS/OCCT/releases/tag/V8_0_2),
- I checked and compared the release,
- @oursland created the [pixi PR for FreeCAD](https://github.com/FreeCAD/FreeCAD/pull/34569), and
- I fixed a failing test in [#34591](https://github.com/FreeCAD/FreeCAD/pull/34591).

In the end, Max could do the release.

### Check waiting issues

Because various issues were waiting for a fix by OCCT and a new OCCT was
released, I verified which waiting issues could be closed.

- [#6538 (closed)](https://github.com/FreeCAD/FreeCAD/issues/6538)
- [#13023 (closed)](https://github.com/FreeCAD/FreeCAD/issues/13023)
- [#16968 (closed)](https://github.com/FreeCAD/FreeCAD/issues/16968)
- [#18290 (closed)](https://github.com/FreeCAD/FreeCAD/issues/18290)
- [#18956 (closed)](https://github.com/FreeCAD/FreeCAD/issues/18956)
- [#25161 (closed)](https://github.com/FreeCAD/FreeCAD/issues/25161)
- [#33058 (closed)](https://github.com/FreeCAD/FreeCAD/issues/33058)
- [#33758 (closed, but needs fix in OCCT)](https://github.com/FreeCAD/FreeCAD/issues/33758)
- [#33805 (closed)](https://github.com/FreeCAD/FreeCAD/issues/33805)
- [#34373 (closed)](https://github.com/FreeCAD/FreeCAD/issues/34373)
- [#5561 (open, partial fix)](https://github.com/FreeCAD/FreeCAD/issues/5561)
- [#5687 (open, partial fix)](https://github.com/FreeCAD/FreeCAD/issues/5687)
- [#25289 (open, partial fix)](https://github.com/FreeCAD/FreeCAD/issues/25289)
- [#25868 (open, partial fix)](https://github.com/FreeCAD/FreeCAD/issues/25868)
- [#33698 (open, partial fix)](https://github.com/FreeCAD/FreeCAD/issues/33698)
- [#25134 (open)](https://github.com/FreeCAD/FreeCAD/issues/25134)
- [#33786 (open)](https://github.com/FreeCAD/FreeCAD/issues/33786)

Waiting for user input:

- [#23818 (open)](https://github.com/FreeCAD/FreeCAD/issues/23818)

### Issues with crashes

I also submitted issues with crashes:

- [#29352](https://github.com/FreeCAD/FreeCAD/issues/29352)
- [#33758](https://github.com/FreeCAD/FreeCAD/issues/29352), see above
- [#25868](https://github.com/FreeCAD/FreeCAD/issues/25868)
- [#25134](https://github.com/FreeCAD/FreeCAD/issues/25134)


