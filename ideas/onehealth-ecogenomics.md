# One Health Ecosystem Genomics

Reading plants, insects and microbes from the same DNA sample, to understand how ecosystems evolve, adapt and function.

*Concept draft, 24 December 2026. Ideas by Justin Borevitz, expanded by Claude. No references have been added or checked yet.*

## Why do this?

We name species because they look different. Trees differ in leaves, bark and flowers; beetles differ in shells, stripes and spots. But they are not equally different. Some species are old and some are young, and there are many ways to change a spot, a stripe or a leaf.

To understand evolution, adaptation and switches in ecological function, we need to tell apart:

- **Old, truly diverged species**, separate across the whole genome.
- **Young species**, separate at some genes and still sharing others.
- **Segregating genotypes**, which look different but belong to one interbreeding population.

Appearance alone cannot separate these. DNA from several independent places in the genome can.

## Two kinds of evidence

| Evidence | What it tells us | How it can mislead |
|---|---|---|
| Organelle DNA: mitochondria (COI) in insects, chloroplast in plants | One lineage, usually maternal. Many copies per cell, so easier to recover | It is a single history. Hybridisation can move it between species |
| Nuclear DNA: many loci | Many independent histories, so less bias from any one gene. Shows interbreeding | Fewer copies per cell, so harder to recover. Needs more sequencing |

Where the two disagree is often the interesting part: it can point to hybridisation, recent splitting or a sample mix-up.

## One sample, many kingdoms

A single DNA sample may hold plant, insect, fungal and bacterial DNA. Linking three sample types lets us ask how they connect.

| Sample | May contain | Questions |
|---|---|---|
| Leaf | Host plant, leaf microbes, pathogens, insect traces | Which tree is it? What lives on and in the leaf? Do leaf microbes relate to transpiration? |
| Insect | The insect, its last meal, gut microbes, parasites | Which insect is it? What is it eating? Which microbes may help it digest the leaf? |
| Soil and litter | Soil microbes, roots, litter, pupae, frass | Whose roots are here? Does the beetle use the litter? How are nutrients cycled? |

**Why One Health?** Plant, animal, soil and human health share the same microbes, pests and pathogens. Nutrient cycling, pollination and water use all depend on organisms we mostly cannot see.

**Why co-evolution?** If plants, beetles and microbes diversified together, their family trees should partly match. Where they do not match, a host switch is one possible explanation.

## Bias enters at every step

1. **Sampling:** which trees, seasons, tissues and life stages were collected.
2. **Extraction:** tough leaves, insect cuticle, spores and soil all release DNA differently, and some carry compounds that block later steps.
3. **Library:** primers favour some groups and miss others. Shotgun libraries avoid primers but can be swamped by host DNA.
4. **Sorting reads:** separating kingdoms depends on reference databases, which are patchy for Australian species.
5. **Interpretation:** read counts are not organism counts. DNA in a gut may be food, a resident or a passenger.

Blanks, known mixtures and repeat extractions should run alongside real samples so these biases can be measured.

## Why primer design matters

Primers decide what can be seen. A good set must match the target group, avoid the host, span enough variation to separate close species, and overlap existing reference sequences. The same choice is why a larva with eucalypt in its gut can return plant sequence instead of beetle.

- Worked example: [nuclear barcodes for matching larvae to adults](https://jborevitz.github.io/EucBeetle/nuclear-barcodes.html)
- Primer design tool: [epic-primers](https://github.com/jborevitz/EucBeetle/tree/HEAD/tools/epic-primers)

## Projects that use this

| Project | What it contributes | Link |
|---|---|---|
| EucBeetle | Worked example: eucalypts, leaf beetles, their larvae and gut contents | [Site](https://jborevitz.github.io/EucBeetle/), [repo](https://github.com/jborevitz/EucBeetle) |
| Genomics class | Teaching version of the workflow, and possibly student data | **Link to add** |

The shared concept lives here. Each project keeps its own data and links back.

## Next

- [x] Infographics: made, in [EucBeetle](https://github.com/jborevitz/EucBeetle/tree/HEAD/docs/infographics)
- [ ] Move this page to its own repo, suggested name `onehealth-ecogenomics`
- [ ] Link the genomics class
- [ ] Choose the first linked leaf, insect and soil sample set
- [ ] Add and check references
