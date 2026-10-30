# 🌌 SpacePath Wiki

Welcome to the Wiki page of **SpacePath**!

This is a comprehensive guide to using **SpacePath** for the functional-centric analysis of spatial metabolomics and lipidomics ([Figure 1](https://github.com/cbib/SpacePath/wiki#figure-1-spacepath-framework-overview)). Below, you’ll find structured documentation to help you **get started, run analyses, and troubleshoot** with ease.


SpacePath isn’t just a tool—it’s a **versatile framework** that integrates seamlessly into **your custom pipelines and Jupyter notebooks**.


The modular design of its core library lets you seamlessly **extend, adapt, and integrate** with external spatial omics packages, enabling users to build tailored workflows, explore data interactively, or embed SpacePath into larger projects💡.


This guide assumes that you have already installed SpacePath as specified in its [README](https://github.com/cbib/SPACEPATH/blob/main/README.md#installing-spacepath).

> [!IMPORTANT]
> When using SpacePath, please cite our preprint:
> 
> Galvis J, Moreau M, Lillo S, Bomont D, Ledoux L, Zirem Y, Salzet M, Fournier I, Desbenoit N, Daubon T, & Nikolski M (2026). SpacePath enables pathway and molecular-family analysis beyond annotation ambiguity in spatial metabolomics and lipidomics. _bioRxiv_. [https://www.biorxiv.org/content/10.64898/2026.10.16.759546v1](https://www.biorxiv.org/content/10.64898/2026.10.16.759546v1) 
 


---

## 📚 **Table of Contents**
   **Section** | **Description** |
 |-------------|----------------|
 | [🚀 Getting Ready](https://github.com/cbib/SpacePath/wiki/0-Getting-ready) | Modalities of use of SpacePath and how to access example datasets. |
 | [💻 Command-Line Usage](https://github.com/cbib/SpacePath/wiki/1-SpacePath-in-the-command-line) | Run SpacePath from the terminal for seamless analyses. |
 | [📦 Library Usage](https://github.com/cbib/SpacePath/wiki/2-SpacePath-as-library) | Use SpacePath as a Python library to integrate it into your workflow. |
 | [📦 Supplementary Information](https://github.com/cbib/SpacePath/wiki/3-Supplementary-information:-library-usage) | Handle special cases with the SpacePath core library. |
 | [❓ Getting Help](https://github.com/cbib/SpacePath/wiki/4-Getting-Help) | Find support, FAQs, and troubleshooting tips. |

#### Figure 1. SpacePath framework overview

<p align="center"> 
<img width="730" height="550" alt="schema-spacepath" src="https://raw.githubusercontent.com/cbib/SpacePath/main/img/SpacePath-conceptual-schema.png"/><br>
<sup>MSI-based metabolomics/lipidomics data exhibit unresolved isomerism and low pathway coverage, giving rise to the 'ghost metabolome' problem (a). <b>SpacePath</b> (b) addresses annotation ambiguity for per-spot scoring of pathways, and rescues the ghost metabolome through candidate chemical families, offering a unified framework for the spatial cartography of potential metabolic programs.</sup>
</p>


-----

### News

SpacePath is available at [PyPI](https://pypi.org/project/SpacePath/) 🎉  
