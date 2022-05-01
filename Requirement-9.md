1. Make a new GPO rule on mgmt called wallpaper, specifically target OU with w1, w2 and mgmt01 in it

2. Use dfs share or make new shared folder with an image inside of it

3. Edit rule > user config > policies > admin template > desktop > desktop > add wallpaper (make sure its in a shared folder and to specify the specific image) 
![image](https://user-images.githubusercontent.com/71150667/166133994-cf2be64e-0dfa-49a1-82ad-1e8f55d30b77.png)

4. Logout on w1/w2/mgmt01 and log back in to see new wallpaper
![image](https://user-images.githubusercontent.com/71150667/166134071-a8ce96a1-d904-431c-b6bf-32f45cc178b3.png)




USE RSOP.MSC to check which gpo is enabled, used aboved to test the wallpaper being used