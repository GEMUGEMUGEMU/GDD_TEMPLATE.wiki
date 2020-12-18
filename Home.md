# Welcome to the GDD TEMPLATE wiki!

***
## Quick Start!
### Generate documents!
1. From GDD_TEPLATE folder go to ./Utils/global_variables.makefile 
2. Set your project name in _**PRJCT_NAME**_. 
> I have left as an example `PRJCT_NAME=NISHIKIGOI`
3. Form the terminal, open GDD_TEMPLATE folder and execute `make`.
4. All generated documents will be in GDD_TEMPLATE folder.

### Delete all documents!
3. Form the terminal in GDD_TEMPLATE folder execute `make clean`.

***
### Structure:
- Usually every folder has two files:
  - `name_componet.tex`: put content in this file
  - `name_componet_wrapper.tex`: imports its `name_componet.tex`and documents are created from this. 
  - GDD and MDA are wrappers di per se.