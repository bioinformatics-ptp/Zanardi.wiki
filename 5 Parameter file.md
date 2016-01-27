Zanardi parameter file (PARAMETER.txt) is key to obtain the desired results. Users are advised to set up this file carefully. The parameter file can be divided in 3 main sections: 
 - **Software paths** (e.g. path to where third-party software is installed. See the --download option if you don’t have the required software installed).
 - **Input files and general info** (e.g. input files for Zanardi: genotypes, phenotypes, pedigree files, plus general information).
 - **Program options** (e.g. specific for each option)

##1. SOFTWARE PAHTS
Like the section name suggests, this is where paths to third-party software should be specified. If you have one or more of the third-party software already installed in your computer, just provide the link to the executable. If not, please see the --download option in Chapter 3. Note that if you have already Beagle v.3 and/or Beagle v.4 in your computer, the .jar executable should be renamed as beagle3.jar and beagle4.jar for Zanardi to recognize them.
Currently, Zanardy handles the following third-party software (more to come):

 - Plink v1.9 – soon to be Plink v.2 (variable PGM_PLINK),
 - FCgene (variable PGM_FCGENE), 
 - Beagle v.3 (variable PGM_BEAGLE3), 
 - Beagle v.4 (variable PGM_BEAGLE4),
 - Fimpute v2.2 (variable PGM_FIMPUTE),
 - Admixture v1.23 (variable PGM_ADMIXTURE).

Please note that Zanardi checks only the paths required for the analyses required by the user. E.g. if you choose an option that uses only plink (see Chapter 3 for further information on the software used by each option, and Chapter 4 for citing each software used), only the variable PGM_PLINK will be checked.

##2. INPUT FILES AND GENERAL INFO
Here users should provide the full path to the input files and a few – important – general specifications. Following, a list (and a brief explanation) of currently available variables. 

###A) SPECIES AREA
**Variable SPECIES**: This variable specifies the species to be analyzed. This is used to set the number of maximum chromosomes available, which are autosomal and which are not, etc.. Currently available options are (users are asked to state the name of the species; the number of chromosomes are reported to help users setting the right chromosome names/numbers on each of the species): 
 - COW: 29 AU + X (or 30),Y (or 31), XY (or 32), MT (or 33)
 - GOAT: 29 AU + X (or 30),Y (or 31), XY (or 32), MT (or 33)
 - CHICKEN: 38 AU + Z (or 39), W (or 40), ZW (or 41), MT (or 42)
 - DOG: 38 AU + X (or 39),Y (or 40), XY (or 41), MT (or 42)
 - HORSE: 31 AU + X (or 32),Y (or 33), XY (or 34), MT (or 35)
 - MOUSE: 19 AU + X (or 20),Y (or 21), XY (or 22), MT (or 23)
 - SHEEP: 26 AU + X (or 27),Y (or 28), XY (or 29), MT (or 30)
 - HUMAN: 29 AU + X (or 30),Y (or 31), XY (or 32), MT (or 33)
 - PIG(*): 18 AU + X (or 24),Y (or 25), XY (or 26), MT (or 27)
 - ALL: 59 chromosomes (including X,Y,XY,MT that must be coded with letter code. This is the max number of chromosomes that can be provided)

 - (*) since PIG species is not officially supported by PLINK, we included this option to facilitate work for researchers working on this species. Our advice, when preparing the MAP file, is to use X, Y, and MT instead of numbers for choromosme coding.

###B) PLINK FILES (PLINK or INTERBULL files are required)
**Variable INPUT_PED**:One or more PLINK PED format file(s) - with full path, if desired. See next paragraph 3.C.1 or http://pngu.mgh.harvard.edu/~purcell/plink/data.shtml#ped for file format and for more information. If multiple files are provided they should be comma separated (“,”). No blank spaces are admitted.

**Variable INPUT_MAP**: One or more PLINK MAP format file(s) - with full path, if desired. See next paragraph 3.C.1or http://pngu.mgh.harvard.edu/~purcell/plink/data.shtml#map for file format and for more information. If multiple files are provided they should be comma separated (“,”), and they have to follow the same order as the PLINK PED files provided (e.g. if 2 PED files are provided, the first with 50 SNP and the second with 10 SNP, then 2 MAP files are expected, containing 50 rows the first, and 10 rows the second). No blank spaces are admitted.

The general (important) rule is that Zanardi will read each value in the INPUT_PED and link it to the value in the same position in INPUT_MAP. Some simple examples:
 - Single PLINK file couple: One PED and one MAP file couple are specified in the variables INPUT_PED and INPUT_MAP of the parameter file. Imagine you have 2 files: geno.ped and geno.map in a folder named /home/myplink_files. The parameter file should look like this:

  `INPUT_PED=/home/myplink_files/geno.ped`
  `INPUT_MAP=/home/myplink_files/geno.map`

 - Multiple PLINK file couples: If more than one PLINK file couples are analysed together, filenames should simply be comma separated. An infinite number of [PED/MAP] files are allowed. It is important that A) the number of files in INPUT_PED and INPUT_MAP are the same; B) each PED file has its corresponding MAP file in the same position (see example below). For example, following the above example, if the same folder also contains a genoHD.ped and genoHD.map file couple, and the user wishes to analyse all geno[.ped/.map] and genoHD[.ped/.map] files together, the parameter file should now look like this:

  `INPUT_PED=/home/myplink_files/geno.ped,/home/myplink_files/genoHD.ped` 
  `INPUT_MAP=/home/myplink_files/geno.map,/home/myplink_files/genoHD.map`

When multiple files are provided, Zanardi will automatically merge all files using default PLINK merge functionalities (--merge-mode 1). This means only consensus calls are retained, whereas all conflicting calls are set to missing (see PLINK --merge option for further information). 

NOTE: Zanardi does not check for consistency of SNPs, as PLINK already takes care of that. Zanardi will only automatically check PLINK log file(s) and stop if an error message is given. Thus, it is up to the user (e.g. you!) to check if alleles are coded consistently, and if ped/map files are correct!


###C) INTERBULL FILES (PLINK or INTERBULL files are required)
**Variable INPUT_705**: One or more 705 format file(s) - with full path, if desired. If you don’t know what a “705 file” is, see next paragraph 3.C.2 for file format info (in any case, we strongly advise you to use PLINK format, which is much more versatile!). No blank spaces are admitted.

**Variable INPUT_705_MAP**: The map for each chip contained in the 705 files provided. Note that, conversely to what expected for PLINK format files, the number of files in the genotype and map in here may differ. However, similarly to PLINK, the order of SNPs in these files must be the same as in the genotype file (Zanardi will not reorder SNPs based on SNP index; on the contrary it will assume the order is exactly as shown in the map, just as PLINK map files). See next paragraph 3.C.2 for file format and for more information. No blank spaces are admitted.

When a single Interbull 705 file is provided: A single 705 file can contain individuals genotyped with one or more arrays. Imagine you have a genotype 705 file: geno705.txt, which contains individuals genotyped with 3 different arrays. Therefore, 3 “index” or “map” files are required in the INPUT_705_MAP variable (one for each array, let’s say: Index1.txt, Index2.txt and Index3.txt). All files are stored in a folder named /home/my705_files. The parameter file should look like this:

  `INPUT_705=/home/my705_files/geno705.txt`
  `INPUT_705_MAP=/home/my705_files/Index1.txt,/home/my705_files/Index2.txt,/home/my705_files/Index3.txt`

When multiple Interbull 705 files are provided: Similarly to what described for multiple PLINK files, multiple 705 files are accepted, by comma-separating the names of the files to be analysed.

###D) PEDIGREE FILES (OPTIONAL)
**Variable INPUT_PEDIG**: A single pedigree file. All individuals in the genotype file(s) (and their ancestors ) are expected to be in this file. The pedigree should be sorted from old to young. Note that all individuals not coded as missing (e.g. “0”) are expected to be present as individuals (e.g. 1st column) in this file. Zanardi will check the consistency of this file each time a pedigree-related option is called. See next paragraph 3.C.3 for file format and more information. 

###E) PHENOTYPE FILES (OPTIONAL)
**Variable INPUT_PHENO**: A single phenotype (e.g. EBV) file. All individuals in the genotype file(s) are expected to be in this file. See next paragraph 3.C.4 for file format and more information.

###F) OUTPUT FILE NAME (OPTIONAL)
**Variable OUTPUT_NAME**:The (user-defined) output name suffix. Each analysis produces an output file with a fixed prefix (see Chapter 3.E for further info) and a user-defined suffix (optional).

##3. PROGRAM OPTIONS
       These are thoroughly described in the program options page (see section "7 Usage and Options")

