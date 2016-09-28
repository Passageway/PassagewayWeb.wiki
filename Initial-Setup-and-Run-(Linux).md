Here is how you initially set the web app up to run and test.

1. make a folder somewhere and clone this repository with the following command. Then go to that directory. We will use Passageway as an example for the name.  
```bash
mkdir Passageway 
cd Passageway   
git clone https://github.com/Passageway/PassagewayWeb.git
cd PassagewayWeb
```  

3. Then you need to install nodejs with the two following commands  
```bash
sudo apt-get upgrade
curl -sL https://deb.nodesource.com/setup_6.x | sudo -E bash - 
sudo apt-get install -y nodejs
```  

4. Now you need to install gulp and bower
```bash
sudo npm install -g gulp bower --allow-root
```

5. Inside of the PassagewayWeb directory that was cloned from the repository, run the following two commands  
```bash
npm install
bower install
```

6. Then, whenever you want to serve up the webapp, just run the following command within the PassagewayWeb directory  
```bash
gulp serve
```