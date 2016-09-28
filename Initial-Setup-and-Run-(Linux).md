Here is how you initially set the web app up to run and test.

make a folder somewhere and clone this repository with the following command. We will use Passageway as an example for the name.  
`mkdir Passageway`  
`cd Passageway`    
`git clone https://github.com/Passageway/PassagewayWeb.git`  

Then go to that directory:  
`cd Passageway`

Then you need to install nodejs with the two following commands  
`sudo apt-get upgrade`
`curl -sL https://deb.nodesource.com/setup_6.x | sudo -E bash -`  
`sudo apt-get install -y nodejs`  

Now you need to install gulp and bower  
`sudo npm install -g gulp bower --allow-root`

Inside of the PassagewayWeb directory that was cloned from the repository, run the following two commands  
`npm install
bower install`

Then, whenever you want to serve up the webapp, just run the following command within the PassagewayWeb directory  
`gulp serve`
