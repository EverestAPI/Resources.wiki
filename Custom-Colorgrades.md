# Custom Colorgrades

# What is a colorgrade?
A colorgrade is a .png file that is used to shift and/or modify the colors of all assets used in the level at once. Examples of various preexisting colorgrades can be found in the base game, especially with chapter 8 and its hot/cold mechanic.
![cold](https://github.com/user-attachments/assets/a8d4e655-a705-443b-bae6-6960c64fb5ca)
![hot](https://github.com/user-attachments/assets/0fefcf44-392f-453c-a168-6732b016099c)

# Creating the Directories
The directory for the colorgrades in the base game go as follows: Celeste/Content/Graphics/ColorGrading/colorgrade.png. Using the same pathing, we can add our own files without issue. The correct directory to put custom colorgrades in your own map would go as follows: map_name/Graphics/ColorGrading/colorgrade.png. Once all missing folders are made, you are ready to create your own colorgrade.

# Making and Using Your Colorgrade
First, make sure you have software that enables you to shift colors/adjust color balance. Then, using the none.png (pictured below) colorgrade file, you can adjust the image until you see fit.
![none](https://github.com/user-attachments/assets/ae3861d0-be71-4174-9853-dbeae61c5d10)
Save the new colorgrade in the directory you created before (map_name/Graphics/ColorGrading/), and open your map's metadata using either loenn or ahorn. Under the "Colour Grade" dropdown, select your custom colorgrade. If it didn't show up, you can also type in the filename manually. For example, dark.png would be entered as "dark" in the dropdown. Load or reload your map in-game, and it should apply. If it doesn't seem to, make sure you restart the chapter and/or return to map for the change in metadata to take effect.