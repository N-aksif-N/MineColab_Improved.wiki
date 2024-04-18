<p align="center"><a href="https://github.com/N-aksif-N/MineColab"><img src="https://raw.githubusercontent.com/N-aksif-N/MineColab/master/minecolab.png" alt="Logo" height="80"/></a></p>
<h1 align="center">Mine Colab [Improved]</h1>
<p align="center">Run Minecraft Server on Google Colab</p>
<p align="right">
  <a target="_blank" href="https://github.com/N-aksif-N/Minecolab"><img src="https://img.shields.io/github/stars/N-aksif-N/Minecolab.svg?style=social&label=Star" alt="Star"></a>
  <a href="https://colab.research.google.com/github/N-aksif-N/MineColab_Improved/blob/free-config/MineColabImproved.ipynb" target="_parent"><img src="https://colab.research.google.com/assets/colab-badge.svg" alt="Open In Colab"></a>
  <a href="https://github.com/N-aksif-N/MineColab_Improved/releases/download/0.1.1/MinecolabImproved.ipynb" target="_parent"><img src="https://cdn-icons-png.flaticon.com/128/10741/10741247.png" alt="Download" width="20" height="20"></a> 
</p>

Today, I will explain the basic information for developing the main functions. Because each main function has its own small function, I will tell it on the page that describes the main function not in this page.

## Python libraries: 

 Libraries     |    Commands   | Uses                              | X |Libraries     |    Commands   | Uses                              
 ------------- |:-------------:| --------------------------------: |---|------------- |:-------------:| --------------------------------: 
 os            | environ()     | Setting java environment          | X |jproperties   | Properties()      | Read server.properties files
 os.path       | exists()      | Checking exsisting folder         | X |rich          | print()           | print color texts
 requests      | get()         | HTML Parse                        | X |google.colab  | drive()           | Mounting google drive
 time          | sleep()       | Wait for done (Commands)          | X |pyngrok       | ngrok()           | Ngrok connecting
 json          | load()        | Transform to dict type            | X |pyngrok       | conf()            | Ngrok configuring
 json          | dump()        | Dumping dict values to .txt files | X |bs4           | BeautifulSoup4()  | HTML Parse 

## Global variables:
 - drive_path   : Path to your drive files. | `'/content/drive/MyDrive/minecraft'`
 - SERVERCONFIG : Path to your serverconfig.txt file. | `f'{drive_path}/server_list.txt'`
 - COLABCONFIG  : Function but used for getting the path to colabconfig.txt file. | `f"{drive_path}/{server_name}/colabconfig.txt"`

## Files:
- minecraft: The folder which stored all Minecraft server folders
- colabconfig.txt: The file that include dict value: | `{'server_name': 'Your-server-name', 'server_type': 'Your-server-type', 'tunnel_service': 'your-tunnel-service'}`. 
  - If you use ngrok service, colabconfig.txt will include: `{'server_name': 'Your-server-name', 'server_type': 'Your-server-type', 'tunnel_service': 'your-tunnel-service', 'authtoken': 'Your-ngrok-authtoken', 'region': 'Your-region'}`
- serverconfig.txt: The file tell you the server which are in used also the minercraft server list. | `{'server_list': 'Server-list', 'server_in_use': 'Server-in-use'}`
  - If you use ngrok service, serverconfig.txt will include: `{'server_list': 'Server-list', 'server_in_use': 'Server-in-use', "ngrok_proxy": {'tunnel_service': 'your-tunnel-service', 'authtoken': 'Your-ngrok-authtoken', 'region': 'Your-region'}}`

## Function 1: LOG, GET, DOWNLOAD_FILE -- Necessary function

- LOG:
  - Purpose: Print color texts
  - Mechanism: 

![image](https://github.com/N-aksif-N/MineColab_Improved/assets/162333410/f9ddcf7b-4eeb-4abc-be2e-4f136ac14c8c)
 
- GET:
  - Purpose: HTML parse.
  - Mechanism:

![image](https://github.com/N-aksif-N/MineColab_Improved/assets/162333410/839a808c-8177-4b9f-96cb-fe8ae5719ef8)

- DOWNLOAD_FILE:
  - Purpose: Download jar files.
  - Mechanism: 

![image](https://github.com/N-aksif-N/MineColab_Improved/assets/162333410/212b3731-fdba-461c-b7ff-4ae3c848e2b0)

## Function 2: COLABCONFIG_LOAD, SERVER_IN_USE

- COLABCONFIG_LOAD:
  - Purpose: Load colabconfig content
  - Mechanism: 

![image](https://github.com/N-aksif-N/MineColab_Improved/assets/162333410/6fc23fb7-e53f-43a7-88be-5a655df26735)

- SERVER_IN_USE:
  - Purpose:
     - Check whether server_name exists.
     - Get servers that are in use. (if server_name is an empty string)
  - Mechanism: 

![image](https://github.com/N-aksif-N/MineColab_Improved/assets/162333410/a1f6ba3d-3a1b-495c-aa2c-d7a13dd8076a)


That's all. Want more? Check out others in [Wiki](https://github.com/N-aksif-N/MineColab_Improved/wiki)

Want to ask anything? Join the discord: [Minecolab Helper](https://discord.gg/NfhanXBXj5)