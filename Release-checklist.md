## Release checklist
1. Run all tests in **release** mode
   + verify no loading errors in polish/english language
   + singleplayer: enter location, change level, save, load, save & load on map, loading old saves
   + multiplayer: enter location, change level, save, load, save & load on map
1. Update version in Version.h and SaveState.h, replace V_CURRENT
1. Update readme.txt, changelog.txt and other language versions
1. Check copyright date (MainMenu.cpp, resource.rc)
1. Build release version
1. Create pak (remember to check if there aren't any unused files copied from data)
1. Commit changes, create tag
1. Upload zips
1. Update website changelog.txt, add new version to download
1. Add news
1. Update carpgdata/wersja on main website and backup server
1. All done!
