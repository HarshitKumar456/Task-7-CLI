Hello this is my file i make this file using git bash command line.
i get this file content from command line using cat and the file name which content i want to see.
ls --help is used to get all the command which is available for ls.
-L follows redirect
-I show headers only 
grep location filter redirect url

curl https://developer.mozilla.org/en-US/docs/Web/API/WindowOrWorkerGlobalScope/fetch -L -I | grep location | awk '{print "https://developer.mozilla.org"$2}'

grep location filter redirect url and awk is use to concatnate $1 is wriiten and $2 is extracted url from grep and by combining we get https://developer.mozilla.org/en-US/docs/Web/API/Window/fetch.