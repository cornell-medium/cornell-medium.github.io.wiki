What is SASS?
-
Sass stands for syntactically awesome stylesheets. Sass includes a host of features not supported in regular css, including variables, mixins, and include statements. All in all Sass is a great productivity tool and I recommend all developers to get familiar with it. Sass documentation can be found here: http://sass-lang.com/
Set up:
-
###Step 1 
Install sass. On a Macintosh, this is achieved by typing the following in terminal:

    gem install sass

for all other operating systems, documentation can be found here: http://sass-lang.com/install

###Step 2
If you forked the Medium repository, you should have a file named _watch.command in your project directory. By default this script will find all files in the scss sub-directory and aggregate them into a single css file at './css/styles.css'.

In order to get your _watch.command script to work, you'll need to tell sass which directory you're working in. Open your watch command with a text editor and insert your directory in the third line:

     1 #!/bin/bash
     2 
     3 cd ~/your/working/directory/here #edit this line
     4 sass --watch scss:css
     5 echo -e ‘sass is now watching your scss files’;

To find the path to your working directory, navigate to it in terminal. The command 'pwd' will give you the file path.