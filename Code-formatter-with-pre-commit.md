### Deterministic Python code formatting  

Why?   
That enforces an identical style of written code for every programmer in the team :nerd_face:. And also teaches thinking in CleanCode mode (or not, not everyone has to - but the code enters the repo clean, beautiful :unicorn:).  
  
1. Instalation (one command line, global instalation)  
https://black.readthedocs.io/en/latest/installation_and_usage.html#installation  
2. Integration with Pycharm (and others)  
https://black.readthedocs.io/en/stable/editor_integration.html 
3. That is what I prefer with my current team in [HR Buddy](https://github.com/kMatejak/hr-buddy): `black` + `flake8` and `git hooks` that block the addition of more commits before the code is... elegant :wink: The inspiration was the workshop conducted in Warsaw [PL] by Daftcode and this article:   
https://ljvmiranda921.github.io/notebook/2018/06/21/precommits-using-black-and-flake8/  
Pre-commit link:  
https://pre-commit.com/