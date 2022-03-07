## Exemples  
### Using NZArchive to create an archive file (Quite straight forward)  
You've to declare an NZArchive class variable :  
```
NZArchive::Archive NZArc;  
```
You can set a password for encryption (password is a string type, no need to use wstring) :  
```
NZArc.archiveNZ_set_key("MyPassword");  
```
If you want to used multithread compression, you have to set the number of maximal thread (here 4 thread for 4 CPU Cores):  
```
NZArc.archiveNZ_set_number_of_thread(4);  
```
You have to create a FILE pointer to the new archive file (L"wb" mean write and binary):  
```
FILE* fOUT;  
_wfopen_s(&fOUT, L"C:\\PATH_TO_ARCHIVE.NZA", L"wb");  
```
You can write header now :  
```
NZArc.archiveNZ_write_header(fOUT);  
```
For each file you want to add, compressing with level 10 out of 22 and with AES256 encryption :  
```
ADDFILE_ERROR AddingResult = NZArc.archiveNZ_write_add_file(fOUT, L"C:\\FILE_TO_ADD.DAT", L"\\FILEPATH_IN_ARCHIVE.DAT", 10, NZArchive::EncryptionMethod::encAES256);  
```
All files are compressed ? Let's write footer :  
```
NZArc.archiveNZ_write_footer(fOUT);  
```
And ... done !!  NZArchive file is on disk  

### Using NZArchive to create an archive file (with progress report in a second thread using lambda function)  
You've to declare an NZArchive class variable :  
```
static NZArchive::Archive NZArc; // (static variable is needed for accessing from another thread) 
```
You can set a password for encryption (password is a string type, no need to use wstring) :  
```
NZArc.archiveNZ_set_key("MyPassword");
```
If you want to used multithread compression, you have to set the number of maximal thread (here 4 thread for 4 CPU Cores):  
```
NZArc.archiveNZ_set_number_of_thread(4);  
```
NZArchive is static, it's safer to reset progress information by calling this :  
```
NZArc.archiveNZ_write_reset_progress();  
```
You have to create a FILE pointer to the new archive file (L"wb" mean write and binary):  
```
FILE* fOUT;  
_wfopen_s(&fOUT, L"C:\\PATH_TO_ARCHIVE.NZA", L"wb");  
```
You can write header now :  
NZArc.archiveNZ_write_header(fOUT);`  
Here is the tricky parts, you have to create a watch thread that you can interrupt after all files are added to the archive :  
```
static bool KillFileProgressThread; // Kill switch  
std::thread WatchThread([&]() { while (!KillFileProgressThread)  
	{  
		std::this_thread::sleep_for(100ms);  
		auto PercentInformation = NZArc.archiveNZ_write_get_progress_reporting();  
		// Do whatever you want with different progress information :    
		//   
		// PercentInformation.CurrentFile    Name of the file being compressed  
		// PercentInformation.Current        Number of bytes readen  
		// PercentInformation.Total          Number of bytes to read  
		// PercentInformation.Progress       Progression in percent  
	}  
	OutputDebugString(L"I quit this thread !!\n");  
});  
WatchThread.detach();  
```
For each file you want to add, compressing with level 10 out of 22 and with AES256 encryption :  
```
ADDFILE_ERROR AddingResult = NZArc.archiveNZ_write_add_file(fOUT, L"C:\\FILE_TO_ADD.DAT", L"\\FILEPATH_IN_ARCHIVE.DAT", 10, NZArchive::EncryptionMethod::encAES256);  
```
All files are compressed ? Let's inform the watch thread we have finished and wait a little to continue (More than the watch loop wait time):  
```
KillFileProgressThread = true;
std::this_thread::sleepfor(110ms);
```
We can write the footer now :  
```
NZArc.archiveNZ_write_footer(fOUT);  
```
And ... done !!  NZArchive file is on disk  

  
### Extracting all files from an archive  
You've to declare an NZArchive class variable :  
```
static NZArchive::Archive NZArc; // (static variable is needed for accessing from another thread) 
```
You can set a password for decryption (password is a string type, no need to use wstring) :  
```
NZArc.archiveNZ_set_key("MyPassword");
```
You have to open the archive file (L"rb" mean read and binary):  
```
FILE* fIN;  
_wfopen_s(&fIN, L"C:\\PATH_TO_ARCHIVE.NZA", L"rb");  
```
You can extract the file list if needed :  
```
NZArchive::Archive::ArchiveEntry Listing = NZArc.archiveNZ_read_extract_file_list(fIN);
```
Now you can either uncompress a file manually by giving it's index in the archive :
```
NZArc.archiveNZ_read_extract_file_to_this_full_path(fIN,
/*FileIndexInTheArchive*/ 12, L"C:\\Output_Folder", false);
//The third parameter tell's to not rescan the archive header at each access of this function
```
or extract the whole archive :  
```
NZArc.archiveNZ_read_extract_all_files_to(fIN,L"C:\\Output_Folder");
```
And ... done !!  
Selected archive content is on the disk now...  
  
You can use the same thread methods from the archive creation sample to watch progression...
  

### Creation of error recovery files  
It's easy to create, you have to declare an WireHairHelper instance :
```
static NZArchive::WireHairHelper WireHelper;
```
And give it the path of the source file and the parity file to create :
```
WireHelper.SetPATH(/*Source file*/L"C:\\Archive.nza",/*Parity file*/ L"C:\\Archive.nza.npar");
```
You can start generation with a given percentage of redundancy :
```
WireHelper.GenerateNPARfile(/*RedundancyPercent*/ 10);
```
And ... done !!  
  
### Creation of error recovery files with progress information  
It's easy to create, you have to declare an WireHairHelper instance :
```
static NZArchive::WireHairHelper WireHelper;
```
And give it the path of the source file and the parity file to create :
```
WireHelper.SetPATH(/*Source file*/L"C:\\Archive.nza",/*Parity file*/ L"C:\\Archive.nza.npar");
```
Now we set a watching thread with a thread killer boolean :
```
static bool KillFileProgressThread; // Kill switch  
std::thread WatchThread([&]() {
	while (!KillFileProgressThread)
	{
		std::this_thread::sleep_for(100ms);  
		NZArchive::WireHairHelper::Progression lPGType = NZArchive::WireHairHelper::Progression::P_None;
		double Percent = WireHelper.GenerateProgress(lPGType);
        // We get the progression percentage with Percent
        // And with lPGType the step of the creation
	}
OutputDebugString(L"I quit !!\n");
});
WatchThread.detach();
```
You can start generation with a given percentage of redundancy, progression will be reported using the watching thread :
```
WireHelper.GenerateNPARfile(/*RedundancyPercent*/ 10);
```
Generation is done ? Let's inform the watch thread we have finished and wait a little to continue (More than the watch loop wait time):  
```
KillFileProgressThread = true;
std::this_thread::sleepfor(110ms);
```
And ... done !!  

### Controling (and repairing) a parity file  
You have to declare an WireHairHelper instance :
```
static NZArchive::WireHairHelper WireHelper;
```
And give it the path of the source file and the parity file to used for analysis/reparation :
```
WireHelper.SetPATH(/*Source file*/L"C:\\Archive.nza",/*Parity file*/ L"C:\\Archive.nza.npar");
```
You can start the analyze/reparation process :
```
auto Result = wireHelper.ControlAndRepair();
```
File will be first controlled. If reparation is needed and possible it will do so. That's all
 
 You can use the same thread methods from the error recovery files creation sample to watch progression...