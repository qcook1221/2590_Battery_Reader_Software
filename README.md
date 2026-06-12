# 2590-Battery-Reader-Software
Computer Software designed to read data from a 2590 Battery with an Energy Access reader board. Data is stored on CSV file for Battery diagnosis later. 

Rev 01.00.00 -> Initial Release (6/12/2026)
- Deviation of the UBBL06 software
- Left and Right Battery Pages
- Works even if one side of battery is non-functional


# Instructions For Download:
1) Click on the Green <> Code dropdown menu
2) Click "Download ZIP"

# Instructions For Use:
1) Unzip the download file
2) Locate the "Windows 01.00.00" Folder
3) Click on the "read_capture.exe"
4) If the "Windows protected your PC" pops up do the following:
   
      4a) Click "More Info" (will be underlined)
  
      4b) Click "Run anyway" at the bottom of the popup
  
5) The application should now be running.

The user must select the "Choose..." button to select the file name and location. The program defaults to capture.csv. Note that you do not have to put the .csv file at the end of it, the program will automatically force the name of the file to be a .csv format. 

To select the Port click the dropdown menu (just above the "Connect" and "Disconnect" buttons). The COM ports are listed by Serial Numbers, make sure to select the port listed with EAI. 

Once the port is selected click the connect button. This will automatically connect and start getting the necessary data. 

If no battery is attached the screen will show "No Battery" with a little yellow wanring indication next to it. Connect a battery to the reader device and the information will appear on the screen. Once the information has appeared on the screen remove the battery and wait for the "No Battery" to come back to the screen. Repeat this process for as many batteries you want to read. Once complete you can just close the application, and view the data via the CSV file as needed. 

# Recommended Settings:
It is recommended to maximum (full-screen) the application for ease of use. 

It is recommended to start with the device with no battery attached. Once the application shows the "No Battery" indication then attach a battery and start the logging process. 

# Potential Issues:
If the application does not start reading/displaying the data once the battery is attached do the following:

Remove the battery; click disconnect; wait 5s; click connect

If the issue stays presistance open up Putty and connect to the COM port at the 57600 setting. Close Putty and then retry connecting to the device. 
