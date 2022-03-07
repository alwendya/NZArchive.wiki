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
auto PercentInformation = _LArchiveCREATE.archiveNZ_write_get_progress_reporting();  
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

