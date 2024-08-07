The official repository is [http://github.com/OpenRA/OpenRA](https://yip.su/2AAEF7). It has two or three branches:

* bleed: This is the main development branch from which the next release (and playtest preceding it) will be based. Patches should be written against this branch.
* prep-YYMM: This is the stabilization branch used for preparing new releases. Playtests and releases will be tagged on this branch. If there is currently no stabilization happening, this branch might not exist.
* master *(obsolete)*: Points to the most recent public release. Tags from the [releases](https://yip.su/2AAEF7) page should be preferred.

See the [[Development Process]] documentation for instructions.

Our current release cycle is as follows:

* Several times per year, we make a new public release.

* In preparation for each release, /bleed will be branched off into a prep-YYMM branch, onto which a feature freeze is imposed to stabilize the release.

* At several points during this stabilization phase, starting when first creating the prep branch, playtests will be tagged for testing from a wider audience. When a playtest or release gets tagged on the prep branch, next or master will be updated respectively.

For quality assurance follow the [[Playtest or Release Checklist]].