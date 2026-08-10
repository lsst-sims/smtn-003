.. image:: https://img.shields.io/badge/smtn--003-lsst.io-brightgreen.svg
   :target: https://smtn-003.lsst.io/
.. image:: https://github.com/lsst-sims/smtn-003/workflows/CI/badge.svg
   :target: https://github.com/lsst-sims/smtn-003/actions/

##################################
Trailing Losses for Moving Objects
##################################

SMTN-003
========

Calculating trailing losses for moving objects.

**Links:**

- Publication URL: https://smtn-003.lsst.io/
- Alternative editions: https://smtn-003.lsst.io/v
- GitHub repository: https://github.com/lsst-sims/smtn-003
- Build system: https://github.com/lsst-sims/smtn-003/actions/

Build this technical note
=========================

You can clone this repository and build the technote locally if your system has Python 3.12 or later:

.. code-block:: bash

   git clone https://github.com/lsst-sims/smtn-003
   cd smtn-003
   make init
   make html

Repeat the ``make html`` command to rebuild the technote after making changes.
If you need to delete any intermediate files for a clean build, run ``make clean``.

The built technote is located at ``_build/html/index.html``.

Publishing changes to the web
=============================

This technote is published to https://smtn-003.lsst.io/ whenever you push changes to the ``main`` branch on GitHub.
When you push changes to a another branch, a preview of the technote is published to https://smtn-003.lsst.io/v.

Editing this technical note
===========================

The main content of this technote is in ``index.rst`` (a reStructuredText file).
Metadata and configuration is in the ``technote.toml`` file.
For guidance on creating content and information about specifying metadata and configuration, see the Documenteer documentation: https://documenteer.lsst.io/technotes.
