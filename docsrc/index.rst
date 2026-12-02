:site_title: Constructive Elements

.. container:: author-overline

   semantic digital archive • mathematical catalog

=====================
Constructive Elements
=====================

.. image:: _static/medallion.svg
   :alt: Constructive Elements Medallion
   :class: repo-medallion-hero

**Elements 2.0** reorganizes all thirteen books of Euclid's *Elements* into the **G-Index** (``G.1``–``G.601``)—a computable directed acyclic graph (DAG) where every definition, postulate, common notion, and proposition links explicitly to its logical ancestors. Each node pairs tightened mathematical pseudocode, step-by-step ``∵ G.<k>`` proof justifications, interactive vector diagrams, construction videos, and executable SymPy Python scripts alongside Sir Thomas Little Heath's classic English translation.

Catalog & Interactive Reader
----------------------------

.. card:: elements2/index
   :layout: hero
   :highlights: G.17 (Euclid I.1) <elements2/G.17/index>, Begin at G.1 (Point) <elements2/G.1/index>

.. card:: usage/index
   :layout: hero
   :highlights: Inspect G.79 (Pythagorean Theorem) <elements2/G.79/index>, Python API Reference <modules/index>

Key Features
------------

.. container:: home-feature-grid

   .. container:: home-feature-card

      **Computable Dependency DAG**

      Trace every theorem backwards through its exact prerequisite definitions, postulates, and lemmas via ``∵ G.<k>`` links and per-proposition dependency graphs.

   .. container:: home-feature-card

      **Interactive ``:g:`` & ``:eq:`` Figures**

      Hover or click points, segments, circles, and triangles in the prose to highlight them directly on calibrated dark-and-light adaptive SVG plates.

   .. container:: home-feature-card

      **Executable SymPy Constructions**

      Run standalone ``geometor.model`` scripts for constructive propositions with zero floating-point approximation.

Reference & Project
-------------------

.. container:: home-columns

   .. container:: home-col

      .. rubric:: Scholarly Apparatus

      * :doc:`People <people/index>` — Profiles of Euclid, Sir Thomas Heath, Johan Ludvig Heiberg, Proclus, Pappus, and ancient commentators
      * :doc:`Bibliography </bibliography/index>` — Critical Greek editions, manuscript witnesses, and historical translations
      * :doc:`Orphaned Axioms <elements2/orphans>` — Classical definitions, postulates, and common notions outside the main proof DAG

   .. container:: home-col

      .. rubric:: About This Project

      * :doc:`About This Edition <about/index>` — Architectural overview of the G-Index and its links to ``geometor.euclid`` and ``geometor.divine``
      * :doc:`Using This Edition <usage/index>` — Guide to the four reading tracks, interactive highlighting, CLI tools, and Python API
      * :doc:`Research Log <log/index>` & :doc:`Python Modules <modules/index>` — Compilation notes and package reference

.. toctree::
   :maxdepth: 2
   :hidden:

   about/index
   elements2/index
   people/index
   sources/index
   bibliography/index
   usage/index
   log/index
   modules/index
