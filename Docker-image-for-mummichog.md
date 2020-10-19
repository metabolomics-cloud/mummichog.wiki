**Install Docker Engine if not done so**

[https://docs.docker.com/engine/install/](https://docs.docker.com/engine/install/)

**Get Docker Hub image of mummichog latest (2.4.4):**
 
`docker pull shuzhao/mummichog`

**To run image while mapping a local directory (/home/shuzhao/play) to container directory /home**

`docker run -v /home/shuzhao/play:/home -ti shuzhao/mummichog`

**Now we are in the container**

   `root@1d16757e3924:/# `

   `root@1d16757e3924:/# cd home`

**This is the mounted local directory (/home/shuzhao/play), which has input data file**

   `root@1d16757e3924:/home# ls -l testdata*`

   `-rwxr-xr-x 1 root root 419112 Oct 17 16:48 testdata0710.txt`

**To run mummichog**

`root@1d16757e3924:/home# mummichog -f testdata0710.txt -o dockertest2.4.4`

**The result folder looks something like this**

    1603036777.6724281.dockertest2.4.4
    ├── figures
    │   ├── network_modules
    │   │   ├── activity_network.txt
    │   │   ├── module_1.txt
    │   │   ├── module_2.txt
    │   │   └── Node_attributes.txt
    │   ├── plot_moduleModel_dockertest2.4.4.pdf
    │   └── plot_pathwayModel_dockertest2.4.4.pdf
    ├── js
    │   ├── plotly-graphs.js
    │   ├── plotly-latest.min.js
    │   └── result.js
    ├── result.html
    └── tables
        ├── ListOfEmpiricalCompounds.tsv
        ├── mcg_modularanalysis_dockertest2.4.4.tsv
        ├── mcg_modularanalysis_dockertest2.4.4.xlsx
        ├── mcg_pathwayanalysis_dockertest2.4.4.tsv
        ├── mcg_pathwayanalysis_dockertest2.4.4.xlsx
        ├── userInputData.txt
        └── userInput_to_EmpiricalCompounds.tsv

**Open the file result.html in your local web browser for summary report.**

To exit the container: 
   `root@1d16757e3924:/home# exit`

