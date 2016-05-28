## Using Latest Git Version

The latest git-version can be used with the following steps:

1. Download _circuitikzgit.sty_ here https://circuitikz.github.io/circuitikz/circuitikzgit.sty
2. Place it into your local latex project or (for global use) within your local texmf tree (often ~/texmf)
3. Load the package with `\usepackage{circuitikzgit}` instead of `\usepackage{circuitikz}`

The used circuitikz version can checked using the latex commands `\pgfcircversion` and
`\pgfcircversiondate`, respectively.

This can also be used to check the latest version for compatibility issues before upgrading. Therefore just switch between the two \usepackage commands
