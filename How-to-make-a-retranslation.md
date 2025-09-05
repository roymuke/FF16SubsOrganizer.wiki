> [!IMPORTANT]
> The directories on this tutorial are examples. Use your own directories.
## 1. Get subtitles
You have to get the subtitles data from their respective `.pac` file. For that, use [FF16Tools](https://github.com/Nenkai/FF16Tools).
* Open a `cmd` terminal (where `FF16Tools.CLI.exe` is located).
* Get language to translate data (for this example we'll be using english):
```shell
FF16Tools.CLI.exe unpack-all -i "U:\SteamLibrary\steamapps\common\FINAL FANTASY XVI DEMO\data\0001.en.pac" -o "W:\Modding\FFXVI DEMO\subtitles\0001.en"
```
* Get japanese data:
```shell
FF16Tools.CLI.exe unpack-all -i "U:\SteamLibrary\steamapps\common\FINAL FANTASY XVI DEMO\data\0001.ja.pac" -o "W:\Modding\FFXVI DEMO\subtitles\0001.ja"
```
This will extract data from the UI and subtitles on the specified directory.
## 2. Subtitles to `xml`
Once you get the extracted data, convert the `pzd` files into `xml`. Use [FF16Converter](https://github.com/KillzXGaming/FF16Converter) for that.
* Go to your directory: `W:\Modding\FFXVI DEMO\subtitles\0001.en\nxd\text`
* Navigate through `bevent`, `bossbattle`, etc.
* Select all the files inside the current folder, drag and drop them into `FF16Converter.exe`.
## 3. Organize subtitles
After you've gotten all subtitles converted into `xml`, use [FF16SubsOrganizer](https://github.com/roymuke/FF16SubsOrganizer).
* Open a `cmd` terminal (where `FF16SubsOrganizer.py` is located).
* **Convert to `xlsx`:**
```shell
python FF16SubsOrganizer.py to-xlsx -l "W:\Modding\FFXVI DEMO\subtitles\0001.en" -j "W:\Modding\FFXVI DEMO\subtitles\0001.ja" -o "W:\Modding\FFXVI DEMO\subtitles\ff16_subtitles.xlsx"
```
## 4. Replace translation
Once you've finished editing the `xlsx`, by using `FF16SubsOrganizer`, replace with the new translation into the chosen language.
* **Replace new translation into `xml`:**
```shell
python FF16SubsOrganizer.py edit-xml -f "W:\Modding\FFXVI DEMO\subtitles\ff16_subtitles.xlsx" -col I2 -l "W:\Modding\FFXVI DEMO\subtitles\0001.en\nxd\text"
```
## 5. Convert back to `pzd`
Once you have replaced with the new translation, is time to convert back to `pzd`.
* **Convert back to `pzd` in batch:**
```shell
python FF16SubsOrganizer.py convert-batch -c "W:\Modding\FFXVI\FF16Converter 1.4\FF16Converter.exe" -f "W:\Modding\FFXVI DEMO\subtitles\0001.en\nxd\text" -m "W:\Modding\FFXVI DEMO\subtitles\0001.en.retranslated"
```

> [!NOTE]
> It is recommended to use `FF16SubsOrganizer` to convert back to `pzd`. If you convert manually with `FF16Converter`, the program adds `...RB.pzd` (e.g. `bevent0000100.pzd.xmlRB.pzd`) to the name file and it will make tedious the process to rename one-by-one each file.
