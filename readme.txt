STEP 7: Push Code to GitHub

    Part 1
        git download for windows - google it
        download installer and install with default options
        select gitbash also if shown

    Part 2
        login to github.com with gmail - for online repositories
        username - remember that username - it should be one word, no space
        email - remember the one which you used for github.com

        Configure git - VSCode Terminal
            > git --version
            > git config --list   
            > git config --global user.name "Your Name"
            > git config --global user.email "your@email.com"

            Verify Username and Email ?
                > git config --global user.name
                > git config --global user.email





Now working here with update allure
echo "# ciallure" >> README.md
git init
git add README.md
git commit -m "first commit"
git branch -M main
git remote add origin https://github.com/itnewcon/ciallure.git
git push -u origin main








    Go to  GitHub 
    Initialize Git  
    

        git init
        git add .
        git commit -m "Initial Playwright CI setup"
        
    # Connect Repo        
        git remote add origin https://github.com/itnewcon/A4CiCd.git
        git branch -M main
        git push -u origin main
 

 
    Example:
        git init
        git add .
        git commit -m "first commit"
        git branch -M main
        git remote add origin https://github.com/itnewcon/A4CiCd.git
        git push -u origin main