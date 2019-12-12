This repo is for the Python version, while the design and roadmap concerns the overall mummichog project.
R and Java versions will be in separate repositories.
A server version is separate from the core package.

## New in version 2

* New data structures, using “Empirical compound” as intermediate concept 
* Adducts and isotopes are computed based on chemical formula, and grouped by similar retention time
* Redesigned data structure, better user data tracking and web-oriented 

## Roadmap

Mummichog is not intended for annotation, but for handling ambiguous and incomplete annotation in pathway/network analysis. The next version, a project funded by NIH metabolomics consortium, will have a clean separation to take annotation from other tools, e.g. CAMERA.

* Moving to a server version. Development of desktop version will be discontinued.

* Separation of mummichog algorithms from metabolic models, which will go into a new database, and update independently from the software

* Separating the I/O and annotation.

* To establish a common format after annotation to input into core algorithms

* Separating UI. No plotting functions in core module, but JSON is output to be used by visualization tools.

