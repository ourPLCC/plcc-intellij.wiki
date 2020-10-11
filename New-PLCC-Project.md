## Procedure
### 1. Install the plugin from the JetBrains Plugin Marketplace within the IDE (this is not currently done, but can be done easily. Right now, follow the instructions to install and run in the README [here](https://github.com/ourPLCC/plcc-intellij/blob/master/README.md))
  1. File > Settings > select 'Plugins' in the left panel
  1. In the 'Marketplace' tab, search for 'PLCC'
  1. Click the button 'Install' when the 'PLCC' entry is selected

### 2. Create a New Project
1. Project Type Selection Screen
   - If on the home screen, select 'New Project'
   - If in a project already, select: File > New > Project
1. Select 'PLCC' in the left list.
1. Click the Next button
1. Select an IDE in the drop-down box.
   - If the environment variable LIBPLCC is defined on your computer and points to a valid src directory for the PLCC tool, There will be an entry in the drop-down box for this.
   - If in your home directory there is a .plcc directory and it contains folder(s) containing a src directory for the PLCC tool, there will be an entry in the drop-down box for that.
   - There will be an entry in the drop-down box for selecting a PLCC folder from your computer. Use the file picker to choose the folder in which the src file is contained. If the selected folder is valid, the item will be added and be automatically selected.
   - There will be an entry to download the PLCC tool. When selected, it downloads the zip file of the release 2.0.1 from Github into the .plcc directory within your home directory. If you have done this before for the same version, it will overwrite that folder within the .plcc directory. When completed, there will be an entry in the drop-down box that is selected.
1. Click the Next button
1. Select a directory for the project
1. On the files tree view on the left, you should see a ```src``` directory with the folder icon in blue, which is marked as sources root.

