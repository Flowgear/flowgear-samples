# flowgear-samples

> [!WARNING]
> **These samples are for the Flowgear v1 Runtime only.** They are kept so that links from v1 help articles keep working, and they are no longer maintained.
>
> For v2, start from:
>
> * [flowgear-sample-node](https://github.com/Flowgear/flowgear-sample-node): tested v2 custom Node samples built on `Flowgear.Sdk`.
> * [flowgear-sample-app](https://github.com/Flowgear/flowgear-sample-app): a sample App embedded in the Flowgear Console.

## Contents

| Folder | What it holds |
| --- | --- |
| [`shared-workflows`](shared-workflows) | Sample Workflows that v1 help articles import into the Console. |
| [`custom-nodes`](custom-nodes) | A v1 custom Node and test harness, used by the v1 Custom Nodes help article. |
| [`script-node-tester`](script-node-tester) | A .NET Framework console project for debugging v1 Script Node code outside Flowgear. |

## Sample Workflow imports

Help articles link to Sample Workflows through the Console, for example `https://app.flowgear.net/r/import?url=https://flowgear.github.io/flowgear-samples/shared-workflows/<file>.json`. The Console only imports Workflows from `https://flowgear.github.io/flowgear-samples`, which GitHub Pages serves from the `master` branch of this repository.

Do not rename or move this repository, the `shared-workflows` folder or its files: that breaks the help article links.
