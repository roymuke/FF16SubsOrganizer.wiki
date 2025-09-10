> <sub>Updated for v1.2</sub>

> [!IMPORTANT]
> * The directories on this tutorial are examples. Use your own directories.
> * Please, see [FF16SubsOrganizer Requirements](https://github.com/roymuke/FF16SubsOrganizer#requirements) before following this tutorial.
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
Once you get the extracted data, convert the `pzd` files into `xml`. Use [FF16SubsOrganizer](https://github.com/roymuke/FF16SubsOrganizer) with [FF16Converter](https://github.com/KillzXGaming/FF16Converter) for that.
* Open a `cmd` terminal (where `FF16SubsOrganizer.py` is located).
* Use `convert-batch` with `--pzd` as extension to convert to `xml`:
```shell
python FF16SubsOrganizer.py convert-batch -c "W:\Modding\FFXVI\FF16Converter 1.4\FF16Converter.exe" -f "W:\Modding\FFXVI DEMO\subtitles\0001.en\nxd\text" --pzd -m "W:\Modding\FFXVI DEMO\subtitles\EN.xml"
```
* Do the same for japanese subtitles:
```shell
python FF16SubsOrganizer.py convert-batch -c "W:\Modding\FFXVI\FF16Converter 1.4\FF16Converter.exe" -f "W:\Modding\FFXVI DEMO\subtitles\0001.ja\nxd\text" --pzd -m "W:\Modding\FFXVI DEMO\subtitles\JA.xml"
```

## 3. Organize subtitles
After you've gotten all subtitles converted into `xml`, organize the subtitles with `FF16SubsOrganizer`.
* Use the previous `cmd` terminal.
* Generate a `xlsx`:
```shell
python FF16SubsOrganizer.py to-xlsx -l "W:\Modding\FFXVI DEMO\subtitles\EN.xml" -j "W:\Modding\FFXVI DEMO\subtitles\JA.xml" -o "W:\Modding\FFXVI DEMO\subtitles\ff16_subtitles.xlsx"
```
Now you can edit this `xlsx` to create your new translation.
## 4. Replace translation
Once you've finished editing the `xlsx`, replace with the new translation into the chosen language with `FF16SubsOrganizer`.
* Open a `cmd` terminal (assuming it will take some time).
* Replace new translation into `xml`:
```shell
python FF16SubsOrganizer.py edit-xml -f "W:\Modding\FFXVI DEMO\subtitles\ff16_subtitles.xlsx" -col I2 -l "W:\Modding\FFXVI DEMO\subtitles\EN.xml"
```
## 5. Convert back to `pzd`
Once you have replaced with the new translation, is time to convert back to `pzd`.
* Use previous `cmd` terminal.
* Convert the `xml` back to `pzd` using `--xml` as extension:
```shell
python FF16SubsOrganizer.py convert-batch -c "W:\Modding\FFXVI\FF16Converter 1.4\FF16Converter.exe" -f "W:\Modding\FFXVI DEMO\subtitles\EN.xml" --xml -m "W:\Modding\FFXVI DEMO\subtitles\0001.en.retranslated\nxd\text"
```
* Copy the `.path` file from `W:\Modding\FFXVI DEMO\subtitles\0001.en\nxd` and paste into the new `W:\Modding\FFXVI DEMO\subtitles\0001.en.retranslated\nxd`.

> [!NOTE]
> It is recommended to use `FF16SubsOrganizer` to convert back to `pzd`. If you convert manually with `FF16Converter`, the program adds `...RB.pzd` (e.g. `bevent0000100.pzd.xmlRB.pzd`) to the name file and it will make tedious the process to rename one-by-one each file.
## 6. Repack
Follow [this tutorial](https://nenkai.github.io/ffxvi-modding/modding/installing_mods/) (with additional info from [this](https://github.com/Nenkai/FF16Tools#modding)) to repack your translation mod.

Since `FF16SubsOrganizer` hasn't been tested with [Reloaded-II Mod Manager](https://github.com/Reloaded-Project/Reloaded-II), for now I recommend to use the _manual mod method_.