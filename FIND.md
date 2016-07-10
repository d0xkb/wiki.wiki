##### BY NAME
`find . -name 'foo'` # find files containing _foo_    
`find . -name '*.conf'` # find files containing _conf_ suffix  
`find . -name 'foo_*.conf'` # find files starting with _foo_ and with _conf_ suffix  

##### BY MODIFICATION DATE
`find . -mtime +0` # find files modified greater than 24 hours ago  
`find . -mtime 0` # find files modified between now and 1 day ago (i.e., in the past 24 hours only)  
`find . -mtime -1` # find files modified less than 1 day ago (SAME AS -mtime 0)  
`find . -mtime 1` # find files modified between 24 and 48 hours ago  
`find . -mtime +1` # find files modified more than 48 hours ago

##### BY TYPE
`find . -type f -name 'foo'` # find files called _foo_  
`find . -type d -name 'foo'` # find directories called _foo_  
`find . -type f \! -name \*.conf` # find files excluding _conf_ suffix  

##### EXEC
`-exec rm -rfv {} \;` # delete (even with files inside folders)    
`-exec dos2unix {} \;` # convert all files to UNIX text file  
`-exec chmod 755 {} \;` # change permissions  
`-exec ls -al {} \;` # find all files and print details about them