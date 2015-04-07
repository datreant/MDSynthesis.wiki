We hope to have releases every few months leading up to a 1.0 release by mid-2016. Until then, file schema may change and APIs may break, but as new things are introduced changes will be handled with care. Changes will also be documented in the release notes on this wiki.

# 0.5.0
The first release should come before the end of April 2015. This will include:
* ``Sim`` objects for persistent access to individual simulation data and metadata
* ``Group`` objects for persistent access to aggregations of ``Sim`` and other ``Group`` objects

These objects form the basic core of MDSynthesis, so their basic features will be robust. There will be more to come for each of them in future releases, however. Each object will feature the basic ability to find other files (toplogies, trajectories for ``Sim``, members for ``Group``) in the filesystem when they go missing.