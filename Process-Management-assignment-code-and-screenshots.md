Question 1

![step1](https://github.com/user-attachments/assets/567983e2-e267-4461-a3a0-ed6a72df3738)

Question 2
![step2](https://github.com/user-attachments/assets/c0890209-3881-45f3-b302-55546edeed49)

Question 3
![step3](https://github.com/user-attachments/assets/e51f49fe-73b2-44f5-ba15-8128f15d4a1d)


Question 4 code:

# 4) Write a PowerShell script that 
# a) If an instance of it is not running already, it starts Google Chrome web browser and directs it Champlain.edu
# b) If an instance is already running, stops it

#I get an error at the condition, but it still runs past and executes what I want it to... Don't understand why its throwing an error yet still works

if(!(Get-Process -Name chrome))
{
    Start-Process 'C:\Program Files\Google\Chrome\Application\chrome.exe' -ArgumentList '--start-fullscreen', 'https://www.champlain.edu/'
}
else
{
    Stop-Process -Name chrome
}