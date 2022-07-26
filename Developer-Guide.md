# dAppstore Developer Guide:
Thus guide will help you understand how the dAppstore is build.<br/>
If after reading this guide you understand what we did, please contact us immeditaly and explain it to us.

##  Web Frontend
### React
The frontend is based on the React framework.<br/>
Components are located the 'pages' folder. <br/>
Some popular libraries are used, such as MDBootrap for components, Formik for forms, Yup for for form validation, "react-table" for tables(duh), ReactRouter for routing and more. <br/>

The main/purchased/published pages are populated with apps from the blockchain (called per-page).


### Web3JS
We used Web3JS to communicate with the smart contract.<br/>
All the functions which communicate directly with the blockchain are under the "Web3Communication" folder.<br/>
The dAppstore ABI and adress are stored here as well.<br/>

Webapp is currently hosted at : https://dappstore236371.pythonanywhere.com/#/ .<br/>

We use WalletConnect as a bridge between our application and web3 wallets such as Metamask and more.<br/>

Don't forget to run "npm install" under the "reactapp" folder!

## Desktop App
The desktop application is based on the "Electron" framework.<br/>
Electron allows us to display the very same web application, but as a desktop application, with some additional capabilities which are not possible for an app running in a web browser environment (such as freely access the filesystem).<br/>
It's files are located under the Frontend repo, under the "electron" folder.<br/>

When developing, serve React on localhost:3000 (or change it under ElectronCommunication/SharedElectronConstants). This allows the usage of hot-reload for a swift development.<br/>
When packaged, no other operations need to be done aside from clicking the .exe.<br/>

Communication between the fronent and the electron environment is done via messages. All messages are send from the "Shared/utils.tsx" module. <br/>
In the fronend call "ipcRenderer.invoke()" to send a message, and respond to it in the electron environment by using "ipcMain.handle()".  <br/>
Return a value by using a regular "return" statement.<br/>

The "status"and "upload" pages  are displayed only in the desktop app.<br/>
Also, options to download & update in other pages are available only when using the desktop app.<br/>

All operations which involve seeding torrent, downloading torrent, getting the current active torrents (in the status page) or validating SHA values use the Electron side of the application to perform said operations.


### Electron Store
We use the "electron-store" library to save the user's session data (in a json file, under the hood). <br/>
We use it to remember which torrents the user seeded/downloaded in their previous session (identified by their private key) and re-seed/re-download the torrents in their new seassion.<br/>

### WebTorrent
We use the "Webtorrent" library to handle torrent download and seeding.<br/>

### Packaging
run "npm run build" to make sure the packaged app will contain the lastest version of your react-app.<br/>
run "npm run make" to package the app. The installer will be available under the "out" folder when finished.<br/>
Note: can take a long time.<br/>

# DB-API
A service from which the application can query a database. <br/>
Used for filtering apps.<br/>

found under the "db-api" repo.<br/>

The Postgres database is hosted on ElephantSQL.<br/>


## DB-Updater
A separate application which listens to dAppstore contract events and updates the database accordingly.<br/>
Needs to run on "some machine in the world" when using the app, otherwise filtering results may be wrong.<br/>

Is separate because no free hosting service will give you cpu time for infinite "while" loops for free (polling the blockchain).<br/>


# Solidity Smart Contracts
Found under the "SmartContracts" repo.<br/>
This repo contains the code for our dAppstore contract and tests which rely on Truffle and Ganache to run.<br/>

### Architecture
The design is based on principles of OOP.<br/>
Each user and each app are given their own contract, which contains some methods that can update or retrieve data. <br/>
There is also a main contract called **dAppStore** which generates instances of the user and app contracts when needed and manages them.<br/>

We used ‘Ownable’ contracts for app and user contracts to limit access to the data. With this type of contract some methods are only accessible by an 'owner' contract (in our case the main dAppStore contract). <br/> 
This assures that our contracts have a single entry point, and are accessible/mutable solely by using the dAppstore API.<br/>

The smart contracts are all written in solidity and located in the ‘contracts’ folder.<br/>
The main library we used is _OpenZeppelin_, which is often referred to as "Solidity's Standard Library" and contains many useful functions such as 
Enumerable Mappings, Ownable Contracts and many more that made this project easier to write.<br/>


Our goal was to achieve a fully decentralized dapp, not only it relies on the blockchain, but once deployed there will be no owner for the contract.
This path is somewhat limiting and prevents any possible upgrades to the dapp over time. Even if disassembled to more contracts and lesser parts, none of them are replaceable. This is why we added built in tests to make sure the behavior and api of the dapp acts according to our design and plans (Although TDD should be implemented regardless of the mutability of the code).<br/>

### Tests
Using truffle suite as the testing framework we added tests that provide use cases for the dAppstore to assure that it is working correctly before it is deployed. <br/>
The tests are written using Javascript with the help of libraries such as Chai and Mocha which help make the code more readable.<br/>

The Truffle framework uses a test network provided by a tool called Ganache, to which it deploys the contracts. This provides us with a fairely accurate simulation of the production environment and even provides a GUI that can be helpful in some cases.<br/>

To run the tests, first install truffle suite and work according to the guide:<br/>
https://trufflesuite.com/tutorial/  <br/>
To compile the contracts and run the tests, use the command: "_truffle test_" <br/>

### Deployment
To deploy the smart contracts to the Ethereum network, refer to the following link: <br/>
https://ethereum.org/en/developers/docs/smart-contracts/deploying/    <br/>
Note that you will need some Ethereum and a connected wallet. <br/>
It is possible to use the contract without interacting with the React based GUI, one example for that is using the site:  <br/>
https://remix.ethereum.org/ <br/>
Which allows to write, deploy and interact with already existing contracts. <br/>
