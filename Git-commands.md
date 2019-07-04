# Git commands
### Contents:
* [Setup](#setup)
* [Список всех настроек](#settings_list)
* [Clone repo](#clone_repo)
* [Инициализация локального репозитория](#init)
* [Добавить локальный репозиторий в GitHub](#add_local_repo)
* [File actions](#file_actions)
* [Stage](#stage)
* [Commit](#commit)
* [Pull](#pull)
* [Push](#push)
* [History](#history)
* [Branches](#branches)
* [Checkout](#checkout)
* [Revert](#revert)
* [Clean](#clean)
* [SSH](#ssh)


### Setup <a name="setup"></a>
	git config --global user.name "user name"
	git config --global user.email "user email"
	git congig --global core.editor "sublime"
	git config diff.tool winmerge
	git config --global color.ui true

### Список всех настроек <a name="settings_list"></a>
	git config --global --list
	
	
### Clone repo <a name="clone_repo"></a>
	git clone https://github.com/siverka/github-demo.git
	git clone https://github.com/libgit2/libgit2 mylibgit

### Инициализация локального репозитория `project-name`, находимся в самой папке: <a name="init"></a>
	git init
	git init project-name

### Добавить локальный репозиторий в GitHub: <a name="add_local_repo"></a>
* создать на GitHub'е репозиторий, запомнить его repo_url
* в командной строке из локального репозиторий:  
    `git remote add origin repo_url`
* запушить:  
    `git push origin master`

### File actions <a name="file_actions"></a>
* Переименовать, переместить
	`git mv file file1`
* Удалить
	`git rm file_name`
* Удалить из индекса (unstage), но оставить в рабочем каталоге
	`git rm --cached file_name`
* Удалить из индекса, удалить из рабочего каталога, выполнит stage удаления
	`git rm file`
* Удалить все файлы имеющие расширение `.log`, находящиеся в директории `log`
        `git rm log/\*.log`


### Stage <a name="stage"></a>
* Stage file
	`git add file_name`
* Stage all untracked files:
	`git all . `
* Unstage file
	`git reset <filename>`
* Unstage all files
	`git reset`
* Отмена локальных изменений в файле `filename`
	`git checkout -- <filename>`
* Удалить все изменения в рабочей директории, включая staged изменения, возвращает к состоянию последнего коммита
	`git reset --hard`
* Откатить до коммита `commit-id` (`commit-id` станет последним коммитом), но все изменения становятся локальными изменениями 
	`git reset <commit-id>`
* Откатить до коммита `commit-id` (`commit-id` станет последним коммитом), удаляет все изменения, относящиеся к коммитам после `commit-id`
	`git reset --hard <commit-id>`

### Commit <a name="commit"></a>
* Commit file
	`git commit -m 'Comment text'`
* Добавить и закоммитить одной командой
	`git commit -a -m 'Comment text'`
	`git commit -am 'Comment text'`
* Изменение коммита:
	`git commit -m 'initial commit'`
	`git add forgotten_file`
	`git commit --amend`


### Pull <a name="pull"></a>
`origin` - remote repository, `master` - master branch of the remote repository
	`git pull origin master`

### Push <a name="push"></a>
`origin` - remote repository, `master` - master branch of the local repository
	`git push origin master`


### History <a name="history"></a>
* номер коммита и сообщение:
    `git log --oneline`
* история коммитов файла `filename`:
    `git log filename`
* коммиты с даты 2017-09-25:
    `git log --since=2017-09-25`
* коммиты до даты 2017-09-25:
    `git log --until=2017-09-25`
* коммиты между коммитами (`id1`, `id2`], id'ники могут быть короткими, как в [`git log --oneline`]:
    `git log id1..id2`
    `git log id1..id2 --oneline`
* последние `n` коммитов:
    `git log - n --oneline`
* коммиты конкретного автора:
    `git log --author="username"`
* `p` - patch, показывает детальные изменения по коммитам:
    `git log -p`
* показать историю коммитов, затрагиваюище изменения только в папке `<folder-name>`
    `git log <folder-name>`
    `git log --pretty --graph`
    `git log --oneline --decorate --graph --all`
    `git log --grep="regular_expression"`

	
### Branches <a name="branches"></a>
* Список всех имеющихся веток, * отмечена ветка, в которой сейчас находимся
    `git branch`
* Создать ветку
    `git branch branch_name`
* Переключение в ветку
    `git checkout branch_name`
* Создание ветки и переключение в нее
    `git checkout -b branch_name`
* Мёрдж ветки branch1 в ветку branch2
    `git checkout branch2`
    `git merge branch1`
* Удаление ветки после мерджа
    `git branch -d branch_name`
* Удаление ветки до мерджа с потерей всех изменений в ветке
    `git branch -D branch_name`
* Список последних коммитов на каждой из веток
    `git branch -v`
* Список только тех веток, которые слили (или не слили) в ветку, на которой сейчас находимся
    `git branch --merged`
    `git branch --no-merged`


### Checkout <a name="checkout"></a>
* привести все файлы в рабочей директории к состоянию, в котором они были на момент коммита `commit-id`
    `git checkout <commit-id>`
* привести файл filename к состоянию в котором он был на момент коммита `commit-id`, меняет состояние индекса (в status будет видно, что файл `filename` был изменен)
    `git checkout <commit-id> <filename>`
* вернуться обратно к up to date состоянию
    `git checkout HEAD <filename>`
* отревёртить файл `filename` к коммиту `commit-id`
    `git checkout <commit-id> <filename>`
    `закоммитить изменения`

### Revert <a name="revert"></a>
реверт текущего коммита:
    `git revert HEAD`

### Clean <a name="clean"></a>
Удаляет неотслеживаемые файлы из рабочей директории, но не удаляет ignored файлы
* покажет, какие файлы будут удалены, если вызвать clean, но на самом деле не удалит их, некое preview
    `git clean -n`
* настоящий clean с удалением untracked файлов по всему проекту
     `git clean -f`
* clean в рамках `pat`h - некоторая папка в проекте - удаляет untracked файлы только в папке `path`
    `git clean -f <path>`
* удалить untracked файлы и папки в проекте
    `git clean -df`
* удаляет untracked или ignored файлы
    `git clean -xf`


### SSH <a name="ssh"></a>
* [Windows](https://support.automaticsync.com/hc/en-us/articles/202357115-Generating-an-SSH-Key-on-Windows)
* Mac:
	* generate ssh key pair  
	     `ssh-keygen`  
	           -t - type of the key: rsa or dsa  
		   -b - key length: 4096   
		   -C - comment: helps to distinguish key pairs  
	`ssh-keygen -t rsa -b 4096 -C "key pair generation demo"`  
	* если пароль не задан, можно не стартовать агента  
	    start ssh agent
	    `eval "$(ssh-agent -s)"`  
	    add ssh key to ssh agent
	    `ssh-add ~/.ssh/id_rsa.pub`

* Add ssh key to github
	* скопировать public key
	* на github: profile -> settings -> ssh keys -> new ssh keys

* Check SSH connection with github   
В git репозитории  
    `ssh -T -p 443 git@ssh.github.com`  
    `ssh -T git@ssh.github.com`

* Switch https protocol to ssh
	`<username>`, `<repo>`: git repo name  
	`git remote set-url origin git@github.com:<username>/<repo>.git`

* Switch ssh to https
	* проверить, какой протокол используется сейчас  
		`git remote -v`

	* `<https-url>` - url git репозитория  
	        `git remote set-url origin <https-url>`

* Add password to ssh key  
	`ssh-keygen -p`  
	выбрать файл с private key

