A Java visualizer based on [`JGraphX`](https://github.com/jgraph/jgraphx) framework, under BSD license. The project is being developed for the [International Union for Conservation of Nature](https://www.iucn.org), to provide a tool for scientists to visualize their conceptual models of biological systems.

## Development

Based on `JGraphX` framework, under BSD license. We chose Java framework with the goal of cross platform in mind.

### Current Stage

The software that we have developed is located within the `edu.clarku.IUCN` package. We have accomplished:

- Custom shapes and connectors according to IUCN recommendations.
 - A connector shape with markers in the middle, and/or is curved defined in `DecoratedCurvedConnectorAbstractShape`.
 - A parallelogram shape in `ParallelogramShape`.

- Custom shapes are added to the shapes library via the `styles.xml`.

- Utilities in `GeometryUtil` such as finding intersecting line segments, and self-defined constants in `IUCNConstants`.

- Some graph models under the `models` package. The are the draft ground works for future graph analysis functionalities.

- Customized UI elements and functionalities, in the `GraphEditor` class. This class extends `BasicGraphEditor`. It registers the shapes and styles for use.

- The custom shapes and styles have their own tool icons, drawn with vector drawing software, and put in `view.images` package.

- Some of the classes under the `view.editor` package have been modify to suit the need of this program, like `EditorPalette`, `EditorMenuBar`, `EditorPopupMenu`, and `EditorAboutFrame`, etc.

- Added a few libraries to support PDF export feature.

### Next Phase

We need to work on:

- Database function, which reads in a `csv` file and provide preset labels for each type of element.
- Simple analysis function, telling us how changing one of the factors propagates in the network and affect other factors.