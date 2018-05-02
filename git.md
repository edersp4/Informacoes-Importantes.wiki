[Configurações do Git](#configurações-do-git)

[Comandos do Git](#comandos-no-git)

## Configurações do git ##

### Nestas configurações estão contempladas: ###
-alias que são bem usados
-configuração do winmerge como mergetool e mergediff

```
[user]
    email = ederson@email.com.br
    name = Ederson

[alias]
   co = checkout
   lg = log --all --graph --decorate --oneline --abbrev-commit
   cm = commit
   ac = !git add -A && git commit
   st = status -sb
   tags = tag -l
   branches = branch -a
   remotes = remote -v
   lgo = log --oneline
   lgn = log --oneline --name-only


     
[mergetool]



     prompt = false
     keepBackup = false
     keepTemporaries = false

[merge]
    tool = winmerge

[mergetool "winmerge"]
     name = WinMerge
     trustExitCode = true
     cmd = "c://Users/Desktop/WinMergePortable/App/WinMerge/WinMergeU.exe" -u -e -dl \"Local\" -dr \"Remote\" $LOCAL $REMOTE $MERGED
   
   
 [diff]
     tool = winmerge

[difftool "winmerge"]
     name = WinMerge
     trustExitCode = true
     cmd = "c://Users/Desktop/WinMergePortable/App/WinMerge/WinMergeU.exe" -wr -e -u -dl  \"mine\" -dr \"base\" \"$REMOTE\" \"$LOCAL\"
 	

[core]
 	autocrlf = true
```

## Comandos no git ##

### comandos git ### 

```
git log --pretty=medium = shows the date of commit and committer
git log --since=1.week = shows commit up to a week ago 
git difftool --prompt = show in prompt before to go to diff tool
git push --set-upstream origin [Desenvolvimento] = used to create and sync a branch that no exist in remote repository
git stash clear = clear all stash
git ls-files -ci --exclude-standard = lista todos os arquivos que deveriam ser ignorados pelo git por causa da configuração do git ignore
git ls-files -ci --exclude-standard -z | xargs -0 git rm --cached = remove todos os arquivos que eram para ser ignorados (sem deletar do disco)


quando eu preciso apagar arquivos que não estão no stage 
1- git .add
2- git stash ou reset hard
```



