# Welcome to the GDD TEMPLATE wiki!

***
## Quick Start!
### Generate documents!
1. From GDD_TEPLATE folder go to ./Utils/global_variables.makefile 
2. Set your project name in _**PRJCT_NAME**_. 
> For example `PRJCT_NAME=NISHIKIGOI`
3. Form the terminal, open GDD_TEMPLATE folder and execute `make`.
4. All generated documents will be in GDD_TEMPLATE folder.

### Delete all documents!
3. Form the terminal in GDD_TEMPLATE folder execute `make clean`.

***
### Structure:
- Usually every folder has two files:
  - `section.tex`: put section content in this file
  - `section_wrapper.tex`: imports its `section.tex`and it's used to produce documents. 
  - GDD and MDA are wrappers di per se.