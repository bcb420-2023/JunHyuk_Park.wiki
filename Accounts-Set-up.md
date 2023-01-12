# 1. Accounts Set up

Estimate working time: 3 hours

Took 3 hours. Completed on January 11th.

1. Submitted issue in the Student Wiki repo with your github name to be added to the organization : 
[Github issue](https://github.com/bcb420-2023/Student-wiki/issues/3)

2. Set up my Student Wiki Page in the repo :
[Student Wiki Page](https://github.com/bcb420-2023/JunHyuk_Park/wiki)

3. Started my course journal on my repo wiki :
[Student Wiki Page Journal](https://github.com/bcb420-2023/JunHyuk_Park/wiki#journal)

4. Added links to my wiki and repo to the main page :
[Student Wiki Main Page](https://github.com/bcb420-2023/Student-wiki/wiki/BCB420--2023-Student-Wiki#student-pages)

5. Downloaded and installed Docker :

`$ docker --version`

`Docker version 20.10.21, build baeda1f`

6. Created a new image.

    1. Run Docker Desktop.
    2. Write Dockerfile.

       `FROM risserlin/bcb420-base-image`

    3. Create docker image.
      
       `$ docker build docker -t junhyukpark_bcb420_image`

       `$ docker images`

       `REPOSITORY                 TAG       IMAGE ID       CREATED       SIZE`

       `junhyukpark_bcb420_image   latest    773ca7d894fd   2 weeks ago   4.95GB`
    
    4. Created a container.
   
       `$ docker run -d -e PASSWORD=1 -v "${pwd}:/home/rsutdio/projects" -p 8787:8787 junhyukpark_bcb420_image`

7. Documented my progress as a new entry in my journal.

[My journal](https://github.com/bcb420-2023/JunHyuk_Park/wiki/Accounts-Set-up)

