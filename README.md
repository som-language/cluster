# cluster

A mesh of millions of triangles as a hierarchy of clusters, Nanite's idea, to draw each part as finely as it's seen. Built on meshoptimizer.

A package for [som](https://github.com/Somfic/som). Name it in your `@package.som`:

```som
Package { name: "game", uses: [git("github.com/som-language/cluster", "main")] }
```

Then `use cluster`. The doc at the top of `cluster.som` has an example.
