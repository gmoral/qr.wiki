The color coding in the following diagrams adheres to the colors used in this public description of clean architecture.

![clean_architecture](https://user-images.githubusercontent.com/805764/235361372-5e2e9d29-99c0-48e2-9e8c-fad1733fcbe0.svg)

Each tier represents general areas of responsibility of components and the strict direction of their dependencies going from concrete volatile blue components down to the most abstract and stable yellow components. The outer layers know about any inner layers but not vice versa.