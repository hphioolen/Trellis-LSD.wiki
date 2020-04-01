Maak een nieuwe (lege) Repo aan in Git. 

Open Terminal.
Create a bare clone of the repository.
$ git clone --bare https://github.com/indrukwekkend/old-repository.git

Mirror-push to the new repository.
$ cd old-repository.git

$ git push --mirror https://github.com/indrukwekkend/new-repository.git
Remove the temporary local repository you created earlier.

$ cd ..
$ rm -rf old-repository.git

Ga naar Git en de net gevulde Repo

Download in desktop en geef de "websites" folder aan. Git maakt altijd nieuwe folders aan, dus geef alleen aan het einde van het pad de nieuwe naam van de website. (anders krijg je teveel folders)



