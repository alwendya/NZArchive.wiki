## How to use NZArchive  
First things first, you have to build **ZStandard ** as a library to enable multithread support.  
_(If you include directly Zstandard inside the project, compression is single core only...)_  
  
The easiest things to do is to use Microsoft **VCPKG** to build a .lib library or dll file (_MT or MD_).  
You can also directly download it from ZStandard githup page and use **CMAKE GUI** to build VS project and compile it after.  

For conveniance, Github project include Zstandard library file compiled under VS2019 (v142) in MT mode.  
  
You can the build NZArchive GUI.  
  
<ins>NZArchive HPP library is made of three parts :</ins>  
  * Function in **NZArchive** namespace  _(Standalone function)_  
  * Function in **WireHair Helper** Class  _(Function for creating/ reading error correction file)_  
    *  WireHair Helper can create a correction error file of a certain percentage. If the file is damaged, it can be repaired if there is enough error correction block available...  
  * Function in **NZArchive** Class  _(Function to create/read NZArchive file)_
    *  Archive are created with ZStandard streaming compression, enabling fast compression of large files...  
  
You can go the the ['List of function'](https://github.com/alwendya/NZArchive/wiki/List-of-function) page to see all function inside NZArchive HPP or to the ['Exemples'](https://github.com/alwendya/NZArchive/wiki/Exemples) page to see NZArchive in action.  

