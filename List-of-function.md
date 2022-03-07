## **NZArchive** namespace  

***
  
 * <ins>**NPARInformation**</ins>  
_Structure with NPAR file information._  
   * uint64_t **PercentRedundancy**	`Percentage of error correction block`  
   * uint64_t **kMessageBytes** `Block size`  
   * uint64_t **kPacketSize**	`Packet size`  
   * uint64_t **FILESize** `Archive size`  
   * uint64_t **TABLEFILESize**	`NPAR file size`  
  
 * <ins>**WIREHAIR_RetrieveNPARInformation**</ins>  
```
NPARInformation WIREHAIR_RetrieveNPARInformation(std::wstring _File)
```  
_Retrieve the percentage of Error correction block within a NPAR file._  
   * param **_File** `NPAR file to retrieve percentage of Error correction block`  
   * return **NPARInformation** with parity file information (if PercentRedundancy is 0, file doesn't exist or is unreadable)  
  
* <ins>**ZSTD_EstimateMemoryUsage**</ins>  
```
size_t ZSTD_EstimateMemoryUsage(size_t BufferSize, size_t CompressionLevel, size_t ThreadNumber)
```  
_Estimate the memory usage of a ZSTD context with a given compression level and thread numbers._  
  * param  **BufferSize**		`Size of data to be compressed`  
  * param  **CompressionLevel**	`Compression level (From 1 to 22)`  
  * param  **ThreadNumber**		`Number of thread used for compression`  
  * return **size_t**		, with estimated memory usage in bytes  
  
* <ins>**UTIL_truncate_file_by**</ins>  
```
size_t UTIL_truncate_file_by(FILE* _ArchiveFILE, UINT64 _byteToRemove)
```  
_Truncate archive FILE* from a number of byte._  
  * param  **_ArchiveFILE**		`Pointer to FILE (Archive file)`  
  * param  **_byteToRemove**	`Number of byte to remove from end (Truncate)`  
  * return **bool**		, True if truncate success, False if failed 
  

### **Archive** Class  

***
**Enum Class, structure and important variable**  
* <ins>**magicByte**v`int8_t`</ins>  
_Magic byte definition for NZarchive file header/footer (8 bytes of uint8_t)_  
**magicByte[8]** = { `0x4e, 0x5a, 0x41, 0x1f, 0xd5, 0x8a, 0x71, 0xbe` }  
 
* <ins>**ADDFILE_ERROR** `int8_t`</ins>  
_Error status for file adding operation_  
  * ADDFILE_SUCCESS = 0  
  * ADDFILE_FILEPOINTER_NULL = -1  
  * ADDFILE_FILENOTEXIST = -2  
  * ADDFILE_CANTOPENFILE = -4  
  * ADDFILE_FATALERROR = -5  
 
* <ins>**OP_EXTRACT** `int8_t`</ins>  
_Error status for file extraction operation_  
  * OP_EXTRACT_SUCCESS = 1  
  * OP_EXTRACT_CANTCREATEOUTFILE = 0  
  * OP_EXTRACT_CANTOPENARCHIVE = 2  
  * OP_EXTRACT_CANTOPENPASSWORDERROR = 3  
  * OP_EXTRACT_HASHERRORS = 4  
 
* <ins>**EncryptionMethod** `int8_t`</ins>  
_Enumeration of encryption method_  
  * encNone = 1  
  * encChaCha20 = 2  
  * encAES256 = 4  
 
* <ins>**ZSTD_stream_error** `int8_t`</ins>  
_Error status for ZSTD_stream compression / decompression_  
  * ZS_NoError  
  * ZS_CCTXError  
  * ZS_SourceEmpty  
  * ZS_ErrorConsumingInput  
  * ZS_DCTXError  
 
* <ins>**_ProgressReporting**</ins>  
_Structure representing operation progression_  
  * double **Progress** `Operation progress`  
  * uint64_t **Current** `Current position`  
  * uint64_t **Total** `Total position`  
  * std::wstring **CurrentFile** `Current file treated`  
 
* <ins>**FileChunk**</ins>  
_Structure containing information of a chunk of compressed bytes._  
  * uint64_t **hashCompressed**	`Hash of compressed chunk`  
  * uint64_t **ChunkCompressed** `Compressed chunk size`  
 
* <ins>**FileEntryRead**</ins>  
_Structure containing information of a file entry._  
  * wstring **FullPath** `Path of the file`  
  * bool **isDirectory** `Entry is a folder`  
  * FILETIME **FiletimeA** `File last access time`  
  * FILETIME **FiletimeC** `File creation time`  
  * FILETIME **FiletimeM** `File last modified time`  
  * DWORD **FileAttribute** `File attribute`  
  * uint64_t **PositionInArchive** `Position of the file in the archive`  
  * uint64_t **IndexInArchive** `Index of the file in archive header`  
  * EncryptionMethod **EncryptionMethod** `Method of encryption`  
  * vector<FileChunk> **FileChunks** `Vector of compressed chunks from the file`  
  
* <ins>**ArchiveEntry**</ins>  
_Structure containing archive information._  
  * wstring **NZArchiveVersion**		`Retrieve the version in a wstring of NZArchive used for this archive`  
  * uint64_t **FullArchiveIncludingHeader**	`Full size of the archive (including the header)`  
  * uint64_t **ArchiveHeaderSize**		`Size of the header`  
  * uint64_t **ArchiveSizeCompressed**		`Size of the archive compressed`  
  * uint64_t **ArchiveSizeUncompressed**	`Size of the archive uncompressed`  
  * bool **passwordError**			`Is password incorrect ?`  
  * vector<FileEntryRead> **FileList**		`Vector of FileEntry`  
  * bool **isNZArchiveFile**			`Is the file an NZArchive file ?`  
  * EncryptionMethod **EncryptionMethod**	`Method of encryption`  
 
**Function**  
  
* <ins>**CompAndCrypt**</ins>  
```
void CompAndCrypt(std::vector<std::byte>& _VectorIn, std::vector<std::byte>& _VectorOut, XXH64_hash_t& _HashIn, XXH64_hash_t& _HashOut, int _LevelCompression, EncryptionMethod mCryptMethod)
```  
_Compress and encrypt using Chacha20 encryption a vector of std::byte into a second vector of std::byte with a given level of compression. Retrieve additional information such as hash of input and output vector of std::byte If _VectorOut is null sized after compression, it means operation failed._  
  * param  **_VectorIn**		`Vector of std::byte to be compressed`  
  * param  **_VectorOut**		`Vector of std::byte, empty or not, who will be filled with compressed data`  
  * param  **_HashIn**		`Computed XXHASH64 of uncompressed vector`  
  * param  **_HashOut**		`Computed XXHASH64 of compressed vector`  
  * param  **_LevelCompression**	`From 0 (FAST) to 22 (MAX)`  
  * param  **mCryptInChacha**	_True_: Encrypt with ChaCha20, _False_: Encrypt with AES256  
  * return **None**  
  
* <ins>**DecompAnDecrypt**</ins>  
```
bool DecompAnDecrypt(std::vector<std::byte>& _VectorIn, std::vector<std::byte>& _VectorOut, XXH64_hash_t& _HashIn, XXH64_hash_t& _HashOut, EncryptionMethod mDecryptMethod)
```  
_Decrypt and Uncompress using Chacha20 encryption a vector of std::byte into a second vector of std::byte. Retrieve additional information such as hash of input and output vector of std::byte_  
  * param  **_VectorIn**		`Vector of std::byte with compressed and encrypted data`  
  * param  **_VectorOut**		`Vector of std::byte, MUST BE SIZED TO UNCOMPRESSED DATA LENGTH, who will be filled with uncompressed data`  
  * param  **_HashIn**			`Computed XXHASH64 of uncompressed vector`  
  * param  **_HashOut**		`Computed XXHASH64 of compressed vector`  
  * return **Boolean**, _True_ if decompression is successful, _False_ if something went wrong  
  
* <ins>**ZSTD_stream_compress**</ins>  
```
ZSTD_stream_error ZSTD_stream_compress(std::vector<std::byte>& _VecIN, std::vector<std::byte>& _VecOUT, size_t CompressionLevel = 5, size_t NumThread = 0)
```  
_Compress a vector with ZSTD in stream mode (Meaning multithreading mode enabled)._  
  * param  **_VecIn**		`Vector of std::byte with original data`  
  * param  **_VecOut**		`Vector of std::byte with compressed data (vector will be cleared at the beginning of the process)`  
  * param  **CompressionLevel**	`Compression level (From 1 to 22)`  
  * param  **NumThread**		`Number of thread to be used for compression`  
  * return **ZSTD_stream_error**	, with detailed operation status  
  
* <ins>**ZSTD_stream_uncompress**</ins>  
```
ZSTD_stream_error ZSTD_stream_uncompress(std::vector<std::byte>& _VecIN, std::vector<std::byte>& _VecOUT)
```  
_Uncompress a vector with ZSTD in stream mode._  
  * param  **_VecIn**		`Vector of std::byte with compressed data`  
  * param  **_VecOut**		`Vector of std::byte with uncompressed data (vector will be cleared at the beginning of the process)`  
  * return **ZSTD_stream_error**	, with detailed operation status  
  
* <ins>**archiveNZ_write_header**</ins>  
```
bool archiveNZ_write_header(FILE* _ArchiveFILE, uint16_t _Major = NZArchiveMajor, uint16_t _Minus = NZArchiveMinus, uint16_t _Revision = NZArchiveRevision)
```  
_Write archive header to FILE*. Also Set progression to 0 and restart the header recording of file._  
  * param  **_ArchiveFILE**			`Pointer to a FILE* representing output archive`  
  * param  **Major, _Minus, _Revision**	`Set Version with these arguments`  
  * return **True**	 			if write success, False if failed  

* <ins>**archiveNZ_write_add_file**</ins>  
```
ADDFILE_ERROR archiveNZ_write_add_file(FILE* _ArchiveFILE, std::wstring _FileToAdd, std::wstring _FilePathInArchive, int _CompressionLevel = 3, EncryptionMethod mEncryptMethod = EncryptionMethod::encChaCha20, uint64_t _BUFFER = 32 * 1024 * 1024)
```  
_Write a file from wstring path to given FILE* archive at the given filepath emplacement in the archive with a given compression level in multithread mode. Buffer can be adapted._  
  * param  **_ArchiveFILE**		`Pointer to a FILE* representing output archive`  
  * param  **_FileToAdd**		`Path as wstring to the source file`  
  * param  **_FilePathInArchive**	`Path as wstring to the file emplacement in the archive`  
  * param  **_CompressionLevel**	`From 0 (FAST) to 22 (MAX)`  
  * param  **_BUFFER**		`Defaut 8mb, can be modified`  
  * return **Return** 		ADDFILE_XXXX constant representing operation state:  
    ADDFILE_FILEPOINTER_NULL (Invalide FILE*), ADDFILE_FILENOTEXIST (Source file don't exist), ADDFILE_CANTOPENFILE (Source file can't be read), 
    ADDFILE_FATALERROR (Unknown error), ADDFILE_SUCCESS (Operation success)  

* <ins>**archiveNZ_write_footer**</ins>  
```
bool archiveNZ_write_footer(FILE* _ArchiveFILE)
```  
_Create file footer identified by the MagicByte sequence. Help to know if file is complete when opening it for decompression operation._  
  * param	**_ArchiveFILE**	`Pointer to a FILE* representing output archive`  
  * return	**bool**		_True_ if write success, _False_ if failed  


* <ins>**archiveNZ_write_wstring**</ins>  
```
bool archiveNZ_write_wstring(std::wstring _wstring)
```  
_Write a wstring with Unicode support to the FILE* archive.  
Writing is sequenced as follow : uint64_t (Uncompressed wstring size), uint64_t (Compressed wstring size), std::vector<std::byte> raw data_  
  * param  **_ArchiveFILE**	`Pointer to a FILE* representing output archive`  
  * param  **_wstring**	`wstring to be written`  
  * return **Bool**		, _True_ if write success, _False_ if failed  

* <ins>**archiveNZ_write_set_max_value_for_progress**</ins>  
```
void archiveNZ_write_set_max_value_for_progress(uint64_t _MaxValue)
```  
_Set the max value to be used for progression reporting.  
It's hard to get progression if I don't know the goal, right ? Setting the the total size of operation is mandatory._  
  * param  **_MaxValue**	`Total size of operation`  
  * Return **None**  
  
* <ins>**archiveNZ_write_get_progress_reporting**</ins>  
```
_ProgressReporting archiveNZ_write_get_progress_reporting()
```  
_Retrieve a _ProgressReporting struct filled with percentage of progression, current position of operation, Total position (Total size of operation)_  
  * return     **_ProgressReporting** struct with progress information.  
  
* <ins>**archiveNZ_write_Convert_0_9_to_0_22**</ins>  
```
int archiveNZ_write_Convert_0_9_to_0_22(int _lvl0_9)
```  
_Convert 0-9 Level of compression to 0-22 Zstd standard (0 mean fastest compression)._  
  * param  **_lvl0_9**	`0-9 level of compression`  
  * return **INT**    0-22 value (0 mean fastest compression).  
  
* <ins>**archiveNZ_write_add_memory_vector**</ins>  
```
ADDFILE_ERROR archiveNZ_write_add_memory_vector(FILE* _ArchiveFILE, std::vector<std::byte>& _VectorToCompress, std::wstring _FilePathInArchive, int _CompressionLevel = 3, EncryptionMethod mEncryptCHACHA = EncryptionMethod::encChaCha20, uint64_t _BUFFER = 32 * 1024 * 1024, FILETIME _FILETime_C = { 0,0 }, FILETIME _FILETime_A = { 0,0 }, FILETIME _FILETime_M = { 0,0 }, DWORD _FileAttrib = FILE_ATTRIBUTE_NORMAL, bool _IsDirectory = false)
```  
_Write a vector to given FILE* archive at the given filepath emplacement in the archive with a given compression level. Buffer can be adapted. You can give FILETIME for each state Created, Modified, Last Access If FILETIME value not set, using current date time._  
  * param  **_ArchiveFILE**		`Pointer to a FILE* representing output archive`  
  * param  **_VectorToCompress**	`vector of byte to be added to the file`  
  * param  **_FilePathInArchive**	`Path as wstring to the file emplacement in the archive`  
  * param  **_CompressionLevel**	`From 1 (FAST) to 22 (MAX)`  
  * param  **_BUFFER**		`Defaut 8mb, can be modified`  
  * param  **_FILETime_C**	`FILETIME date and time format for Creation of file`  
  * param  **_FILETime_M**	`FILETIME date and time format for Modification of file`  
  * param  **_FILETime_A**	`FILETIME date and time format for Last access of file`  
  * param  **_FileAttrib**	`DWORD File attribute variable`  
  * param  **_IsDirectory**	`bool Write as a directory or a file ?`  
  * Return **ADDFILE_XXXX** constant representing operation state:  
    ADDFILE_FILEPOINTER_NULL (Invalide FILE*), ADDFILE_FATALERROR (Unknown error), ADDFILE_SUCCESS (Operation success)  
  
* <ins>**archiveNZ_read_extract_file_list**</ins> 
```
const ArchiveEntry archiveNZ_read_extract_file_list(FILE* _ArchiveFILE)
``` 
_Return ArchiveEntry structure containing archive information and file list inside._  
  * param  **_ArchiveFILE**	`Pointer to a FILE* representing input archive`  
  * return **ArchiveEntry** structure  
  
* <ins>**archiveNZ_read_extract_all_files_to**</ins>  
```
const OP_EXTRACT archiveNZ_read_extract_all_files_to(FILE* _ArchiveFILE, std::wstring _PathToExtract)
```  
_Extract all file from FILE* archive to a specified path, if path don't exist, it will be created._  
  * param  **_ArchiveFILE**	`Pointer to a FILE* representing input archive`  
  * param  **_PathToExtract**	`Path destination`  
  * return  **OP_EXTRACT** with given status  
  
* <ins>**archiveNZ_read_extract_all_files_to**</ins>  
```
const OP_EXTRACT archiveNZ_read_extract_all_files_to(FILE* _ArchiveFILE, std::wstring _PathToExtract)
```  
_Extract all file from FILE* archive to a specified path, if path don't exist, it will be created._  
  * param  **_ArchiveFILE** `Pointer to a FILE* representing input archive`  
  * param  **_PathToExtract** `Path destination`  
  * return **OP_EXTRACT** with given status  
  
* <ins>**archiveNZ_read_extract_file_to_this_full_path**</ins>  
```
const OP_EXTRACT archiveNZ_read_extract_file_to_this_full_path(FILE* _ArchiveFILE, size_t _FileIndex, std::wstring _FullPathToExtract, bool UseCachedList = false)
```  
_Extract a single file from FILE* archive with a given index to a specified file path, FileIndex can be retrived from filelist._  
  * param  _ArchiveFILE		`Pointer to a FILE* representing input archive`  
  * param  _FileIndex		`index of the file to be extracted`  
  * param  _FullPathToExtract	`File path destination`  
  * param  UseCachedList	`false: Open archive and get file list / true: Use filelist from previous call of the function, this avoid multiple call to create the file list`  
  * return     OP_EXTRACT with detailed information  
  
* <ins>**archiveNZ_read_extract_file_to_byte_vector**</ins>  
```
const OP_EXTRACT archiveNZ_read_extract_file_to_byte_vector(FILE* _ArchiveFILE, size_t _FileIndex, std::vector<std::byte>& _OutVectorByte)
```  
_Extract a single file from FILE* archive with a given index to a given vector, FileIndex can be retrived from filelist._  
  * param  **_ArchiveFILE** `Pointer to a FILE* representing input archive`  
  * param  **_FileIndex** `index of the file to be extracted`  
  * param  **_OutVectorByte** `Byte Vector with uncompressed file`  
  * return  **OP_EXTRACT** with detailed information  
  
* <ins>**archiveNZ_read_wstring**</ins>  
```
std::wstring archiveNZ_read_wstring()
```  
_Uncompress and decrypt the wstring in the FILE* archive to a wstring.  
Reading is sequenced as follow :  Get uint64_t Uncompressed wstring size, Get uint64_t Compressed wstring size, Fill std::vector<std::byte> with Compressed data, Uncompress and decrypt data then fill a wstring._  
  * param  **_ArchiveFILE** `Pointer to a FILE* representing output archive`  
  * return **wstring** Full wstring at given archive position  
  
* <ins>**archiveNZ_read_get_progress_reporting**</ins>  
```
_ProgressReporting archiveNZ_read_get_progress_reporting()
```  
_Retrieve a _ProgressReporting struct filled with percentage of progression, current position of operation, Total position (Total size of operation)_  
  * Return **_ProgressReporting** struct with progress information.  
  
* <ins>**archiveNZ_read_reset_progress**</ins>  
```
void archiveNZ_read_reset_progress()
```  
_Reset reading progression (ideal for static call to NZArchive)_  
  * Return **Nothing**    
  
* <ins>**archiveNZ_write_reset_progress**</ins>  
```
void archiveNZ_write_reset_progress()
```  
_Reset writing progression (ideal for static call to NZArchive)_  
  * Return **Nothing**    
  
### **WireHair** Class

***
**Enum Class and structure**  
* <ins>**GenerateError** `uint8_t`</ins>  
_Generation error codelist_  
  * G_Success  
  * G_CantOpenNPARFile  
  * G_CantOpenArchiveFile  
  * G_CantInitWirehair  
  * G_UnknownError  

* <ins>**CandRError** `uint8_t`</ins>  
_Control and repair error codelist_  
  * C_CantOpenNPARFile  
  * C_CantOpenArchiveFile  
  * C_ArchiveIsNotSameSize  
  * C_NeedNoRepair  
  * C_CantCreateRepairFile  
  * C_UnknownError  
  * C_RepairSuccess  
  * C_RepairFailedNotEnoughBlockToRepair  

* <ins>**Progression** `uint8_t`</ins>  
_Progression status_  
  * P_None  
  * P_CreateTable  
  * P_AnalysingFile  
  * P_Repairing  
  * P_Error  
  * P_Success  
  
* <ins>**TableNPARblock**</ins>  
_Structure of the parity block_  
  * std::vector<uint64_t>PacketHash Vector `with the hash of each packet`  
  * uint64_t BaseOffset `Offset in parity table`  
  * uint64_t BLOCKid `Id for this block`  
  * uint64_t nbBlockBase `How many base block are present`  
  * uint64_t nbBlockToCreate `How many block to be created based on percentage value`  
  * uint64_t HashSource `Hash of the source block`  
  * uint64_t HashRecovery `Hash of the recovery block`  
  * uint64_t DataSize `Size of the block`  
  * bool BlockCorrupted `Is the block corrupted`  
  * bool needRepairing `Block need repairing (used in reparation progress independently of BlockCorrupted)`  
  
* <ins>**TableNPAR**</ins>  
_Structure of the parity table_  
  * std::vector<TableNPARblock> `Vector parity block`  
  * uint64_t PercentRedundancy `Percentage of redundancy`  
  * uint64_t kMessageBytes `Maximum size for a block`  
  * uint64_t kPacketSize `Size of the packet`  
  * uint64_t FILESize `Size of the complete file`  
   
**Function**  
* <ins>**SetPATH**</ins>  
```
void SetPATH(std::wstring FileToProceed, std::wstring FileNPAR)
```  
_Set path of NPAR file and archive file._  
  * param	**FileToProceed** `Full path of the file to proceed`  
  * param	**FileNPAR** `Length of the random wstring sequence`  
  * return **None**  

* <ins>**GenerateNPARfile**</ins>  
```
GenerateError GenerateNPARfile(int PercentRedundancy)
```  
_Generate a given percentage of recovery block for the source file._  
  * param	**PercentRedundancy**	`Percentage of recovery block to generate basing of the source file`  
  * return	**GenerateError** with the generation status  

* <ins>**GenerateProgress**</ins>  
```
double GenerateProgress(Progression& _CreateType)
```  
_Return the progression of the generation operation._  
  * param	`**_CreateType** (OUT) Retrieve the operation step`  
  * return	**DOUBLE** with the progresion value  

* <ins>**ControlAndRepairProgress**</ins>  
```
double ControlAndRepairProgress(Progression& ProgType)
```
_Return the progression of the Control/repairing operation._  
  * param	**ProgType** `(OUT) Retrieve the operation step`  
  * return	**DOUBLE** with the progresion value  

* <ins>**ControlAndRepair**</ins>  
```
CandRError ControlAndRepair()
```  
_Control and repair if needed the file set with SetFile._  
  * return **CandRError** with the control/reparation status  
