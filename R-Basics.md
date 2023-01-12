1. Installed R

Installed R on my operating system from [CRAN](https://cran.r-project.org/)

2. Installed R studio

Installed R on my operating system from [R studio website](https://rstudio.com/products/rstudio/download/)

On R console, typed `getwd()`

Got `C:/Users/User_name/Documents`

3. Downloaded docker

Downloaded docker from [Docker website](https://www.docker.com/products/docker-desktop)

I followed Windows instruction
    1. Launched docker desktop app.
    2. Navigated to directory on my system that I am going to save all the code.
    3. Launched powershell.
    4. Ran `docker run -e PASSWORD=1 --rm -v ${PWD}:/home/rstudio/projects -p 8787:8787 risserlin/bcb420-base-image:winter2023`

4. Created my first notebook using Docker
    1. Opened a web browser and connected to localhost:8787
    2. Typed password 1
    3. Created my first R notebook in my docker R studio and saved it.
    4. Able to find my newly created file on my computer.

5. Experiment with RStudio and packages
    1. Created a new R notebook
    2. Exercised with commands
```
library()
```
```
ade4       Analysis of
           Ecological Data:
           Exploratory and
           Euclidean Methods in
           Environmental
           Sciences
askpass    Safe Password Entry
           for R, Git, and SSH
assertthat
           Easy Pre and Post
           Assertions
backports
           Reimplementations of
           Functions Introduced
           Since R-3.0.0
base64enc
           Tools for base64
           encoding
Biobase    Biobase: Base
           functions for
           Bioconductor
BiocGenerics
           S4 generic functions
           used in Bioconductor
...
```
Opened a window that shows all packages downloaded on my computer.
```
search()
```
```
 [1] ".GlobalEnv"       
 [2] "tools:rstudio"    
 [3] "package:stats"    
 [4] "package:graphics" 
 [5] "package:grDevices"
 [6] "package:utils"    
 [7] "package:datasets" 
 [8] "package:methods"  
 [9] "Autoloads"        
[10] "package:base" 
```
Showed the packages that are loaded.
```
?vignette
```
This package lists the available vignette; display it rendered in a viewer, and get or edit its R source file.
```R
?install.packages
install.packages("seqinr", repos="https://cran.rstudio.com/")
```
`install.packages` installed new package "seqinr"
```R
library(seqinr)
ls("package:seqinr")
```
```R
  [1] "a"                      
  [2] "aaa"                    
  [3] "AAstat"                 
  [4] "acnucclose"             
  [5] "acnucopen"              
  [6] "al2bp"                  
  [7] "alllistranks"           
  [8] "alr"                    
  [9] "amb"                    
 [10] "as.alignment"
...
```
`ls("package:seqinr")` listed all the functions available at seqinr package.
```
?seqinr::a
```
Opened a method description.
```R
seqinr::a("Tyr")
```
```
[1] "Y"
```
3 characters abbreviation is converted to a single character abbreviation.
```
seqinr::words(3, c("A", "G", "C", "U"))
```
```R
[1] "AAA" "AAG" "AAC" "AAU" "AGA" "AGG"
 [7] "AGC" "AGU" "ACA" "ACG" "ACC" "ACU"
[13] "AUA" "AUG" "AUC" "AUU" "GAA" "GAG"
[19] "GAC" "GAU" "GGA" "GGG" "GGC" "GGU"
[25] "GCA" "GCG" "GCC" "GCU" "GUA" "GUG"
[31] "GUC" "GUU" "CAA" "CAG" "CAC" "CAU"
[37] "CGA" "CGG" "CGC" "CGU" "CCA" "CCG"
[43] "CCC" "CCU" "CUA" "CUG" "CUC" "CUU"
[49] "UAA" "UAG" "UAC" "UAU" "UGA" "UGG"
[55] "UGC" "UGU" "UCA" "UCG" "UCC" "UCU"
[61] "UUA" "UUG" "UUC" "UUU"
```
Generated all combinations available as given length with characters.
```R
?data
```
Loads data sets or show data sets available.
```R
data(package="seqinr")
```
```
AnoukResult
            Expected numeric results
            for Ka and Ks
            computation
ECH         Forensic Genetic Profile
            Allelic Ladder Raw Data
EXP         Vectors of coefficients
            to compute linear forms.
JLO         Forensic Genetic Profile
            Raw Data
SEQINR.UTIL
            utility data for seqinr
SEQINR.UTIL (sysdata)
            utility data for seqinr
aacost      Aerobic cost of
            amino-acids in
            Escherichia coli and G+C
            classes
aaindex     List of 544
            physicochemical and
            biological properties
            for the 20 amino-acids
...
```
Showed all data sets available 
```R
data(aaindex, package="seqinr")
```
```R
?aaindex
```
Opened a description page of aaindex data set.
```R
aaindex$FASG890101 
```
Showed hydrophobicity value of each amino acid.
```R
aaindex$PONJ960101 
```
Showed volumes of each amino acid.
```R
plot(aaindex$FASG890101$I,
     aaindex$PONJ960101$I,
     xlab="hydrophobicity", ylab="volume", type="n")
text(aaindex$FASG890101$I,
     aaindex$PONJ960101$I,
     labels=a(names(aaindex$FASG890101$I)))
```