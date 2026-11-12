To make use of the commands easier, it is recommended to add `FF16Tools` and `FF16SubsOrganizer` to the Windows environment variables.
## Add _FF16Tools_
1. Press the `WIN + R` keys on your keyboard.
2. Paste (or write) `systempropertiesadvanced.exe` in the blank box.
3. Click the `OK` button.
4. Click on the `Environment Variables...` button.
5. At the top list, select the `Path` item, then click on the `Edit...` button.
6. Click the `New` button.
7. Paste (or write) the directory of your `FF16Tools` installation in the marked blank space.
  > [!IMPORTANT]
  > For example, I have it located at `W:\Modding\FFXVI\FF16Tools.CLI-1.13.3`, notice that you don't have to add the `.exe` in there nor add a `\` at the end of the directory.
8. Click the `OK` button.
9. Keep clicking the `OK` buttons from the previous opened windows until every window is closed.
10. To verify you added it correctly, use the command `FF16Tools.CLI.exe --version` on a new Command Prompt (cmd).
## Add _FF16SubsOrganizer_
1. Repeat the steps up to step 6 from the previous section.
2. Paste (or write) the directory where you have located `FF16SubsOrganizer` in the marked blank space.
3. Repeat step 8 and 9 from the previous section.
4. To verify you added it correctly, use the command `FF16SubsOrganizer.py --help` on a new Command Prompt (cmd).