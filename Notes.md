Potential issues:
* ~~Parsing OpenWith options might crash for an initial install for empty text. Needs to be tested.~~ Fixed X2.

Missing:
* ~~Configuration checkbox for prefix tabs.~~ Now a tab title behaviour.
* ~~Configuration GUI for open with.~~ It is simple but works.
* C# doc for methods and classes.

Even more feature ideas:
* Multi select in treesession. - Feature creep at this stage.
* Ability to dock preferences window. ~ Depends if it is easy.
* Openwith to be able to dock. + If time permits.
* Option to create dock grids. ~ If time is available. How to implement can vary. Might be a layouts related issue.
* Evil: Allow any window/application to be dragged into a dock. - Changes the scope of the application into a windows manager.

Problematic issues:
Moving or deleting a session should trigger an update in layouts.

However this appears to be deeply embedded in a third party library. To open all layout files and update each time is excessive.

Each session could use a globally unique id rather than an id space per node. This is easy to implement and falls in line with future changes. It is less flexible for highly dynamic trees with mixed origins. It is also slower as it requires a full tree search to locate a node.

It is possible to iterate all layouts, load into a scope instance, modify the persist string accordingly and to put the layout back.

I think that this problem has always existed with remove and rename. I can't see any provisions for this in the original version so I do not think it should be fixed now.

There is a slight behaviour change. A rename should not invalidate and item in layouts. On the other hand restoring an item by name will cause it to reactivate in the original but not in the new.

Recommendation:
* Propose future plan for a 2.* or 3.* release which removes any legacy elements (backwards compatibility, etc) at best providing importers.

Other items:

https://github.com/jimradford/superputty/issues/543

