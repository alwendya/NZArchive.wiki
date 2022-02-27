### **NZArchive** namespace  

***
**Enum Class, structure and important variable**  
> * <ins>**magicByte**</ins>  
Magic byte definition for NZarchive file header/footer (8 bytes of uint8_t)  
uint8_t **magicByte[8]** = { `0x4e, 0x5a, 0x41, 0x1f, 0xd5, 0x8a, 0x71, 0xbe` }  
 
> * <ins>**ADDFILE_ERROR**</ins>  
Error status for file adding operation  
enum class **ADDFILE_ERROR** : `int8_t`  
{ ADDFILE_SUCCESS = 0, ADDFILE_FILEPOINTER_NULL = -1, ADDFILE_FILENOTEXIST = -2, ADDFILE_CANTOPENFILE = -4, ADDFILE_FATALERROR = -5 }  
 
> * <ins>**OP_EXTRACT**</ins>  
Error status for file extraction operation  
enum class **OP_EXTRACT** :  `int8_t`  
{ OP_EXTRACT_SUCCESS = 1, OP_EXTRACT_CANTCREATEOUTFILE = 0, OP_EXTRACT_CANTOPENARCHIVE = 2, OP_EXTRACT_CANTOPENPASSWORDERROR = 3, OP_EXTRACT_HASHERRORS = 4 }    
 
> * <ins>**EncryptionMethod**</ins>  
Enumeration of encryption method  
enum class **EncryptionMethod** :  `int8_t`  
{ encNone = 1, encChaCha20 = 2, encAES256 = 4 }  
 
> * <ins>**ZSTD_stream_error**</ins>  
Error status for ZSTD_stream compression / decompression  
enum class **ZSTD_stream_error** :  `int8_t`  
{ ZS_NoError, ZS_CCTXError, ZS_SourceEmpty, ZS_ErrorConsumingInput, ZS_DCTXError }  
 
> * <ins>**_ProgressReporting**</ins>  
Structure representing operation progression  
double Progress `Operation progress`  
uint64_t Current `Current position`  
uint64_t Total `Total position`  
std::wstring CurrentFile `Current file treated`  
 
**Function**  
> * <ins>void **CompAndCrypt**(`std::vector<std::byte>& _VectorIn, std::vector<std::byte>& _VectorOut, XXH64_hash_t& _HashIn, XXH64_hash_t& _HashOut, int _LevelCompression, EncryptionMethod mCryptMethod`)</ins>  
**Compress and encrypt using Chacha20 encryption a vector of std::byte into a second vector of std::byte with a given level of compression. Retrieve additional information such as hash of input and output vector of std::byte If _VectorOut is null sized after compression, it means operation failed.**   
param  **_VectorIn**		Vector of std::byte to be compressed  
param  **_VectorOut**		Vector of std::byte, empty or not, who will be filled with compressed data  
param  **_HashIn**		Computed XXHASH64 of uncompressed vector  
param  **_HashOut**		Computed XXHASH64 of compressed vector  
param  **_LevelCompression**	From 0 (FAST) to 22 (MAX)  
param  **mCryptInChacha**	_True_: Encrypt with ChaCha20, _False_: Encrypt with AES256  
return **None**  
  
> * <ins>**Decrypt and Uncompress using Chacha20 encryption a vector of std::byte into a second vector of std::byte. Retrieve additional information such as hash of input and output vector of std::byte**</ins>  
bool **DecompAnDecrypt**(`std::vector<std::byte>& _VectorIn, std::vector<std::byte>& _VectorOut, XXH64_hash_t& _HashIn, XXH64_hash_t& _HashOut, EncryptionMethod mDecryptMethod`)  
param  **_VectorIn**		Vector of std::byte with compressed and encrypted data  
param  **_VectorOut**		Vector of std::byte, MUST BE SIZED TO UNCOMPRESSED DATA LENGTH, who will be filled with uncompressed data  
param  **_HashIn**			Computed XXHASH64 of uncompressed vector  
param  **_HashOut**		Computed XXHASH64 of compressed vector  
return **Boolean**, _True_ if decompression is successful, _False_ if something went wrong  
  
> * <ins>**Compress a vector with ZSTD in stream mode (Meaning multithreading mode enabled).**</ins>  
ZSTD_stream_error **ZSTD_stream_compress**(`std::vector<std::byte>& _VecIN, std::vector<std::byte>& _VecOUT, size_t CompressionLevel = 5, size_t NumThread = 0`)  
param  **_VecIn**		Vector of std::byte with original data
param  **_VecOut**		Vector of std::byte with compressed data (vector will be cleared at the beginning of the process)
param  **CompressionLevel**	Compression level (From 1 to 22)
param  **NumThread**		Number of thread to be used for compression
return **ZSTD_stream_error**	, with detailed operation status
  
> * <ins>**Uncompress a vector with ZSTD in stream mode.**</ins>  
ZSTD_stream_error **ZSTD_stream_uncompress**(`std::vector<std::byte>& _VecIN, std::vector<std::byte>& _VecOUT`)  
param  **_VecIn**		Vector of std::byte with compressed data  
param  **_VecOut**		Vector of std::byte with uncompressed data (vector will be cleared at the beginning of the process)  
return **ZSTD_stream_error**	, with detailed operation status  
  
> * <ins>**Estimate the memory usage of a ZSTD context with a given compression level and thread numbers.**</ins>  
size_t **ZSTD_EstimateMemoryUsage**(`size_t BufferSize, size_t CompressionLevel, size_t ThreadNumber`)  
param  **BufferSize**		Size of data to be compressed   
param  **CompressionLevel**	Compression level (From 1 to 22)  
param  **ThreadNumber**		Number of thread used for compression  
return **size_t**		, with estimated memory usage in bytes  
  
> * <ins>**Write archive header to FILE*. Also Set progression to 0 and restart the header recording of file**</ins>  
bool **archiveNZ_write_header**(`FILE* _ArchiveFILE, uint16_t _Major = NZArchiveMajor, uint16_t _Minus = NZArchiveMinus, uint16_t _Revision = NZArchiveRevision`)  
param  **_ArchiveFILE**			Pointer to a FILE* representing output archive  
param  **Major, _Minus, _Revision**	: Set Version with these arguments  
return **True**	 			if write success, False if failed  

> * <ins>**Write a file from wstring path to given FILE* archive at the given filepath emplacement in the archive with a given compression level in multithread mode. Buffer can be adapted.**</ins>  
ADDFILE_ERROR **archiveNZ_write_add_file**(`FILE* _ArchiveFILE, std::wstring _FileToAdd, std::wstring _FilePathInArchive, int _CompressionLevel = 3, EncryptionMethod mEncryptMethod = EncryptionMethod::encChaCha20, uint64_t _BUFFER = 32 * 1024 * 1024`)  
param  **_ArchiveFILE**		Pointer to a FILE* representing output archive  
param  **_FileToAdd**		Path as wstring to the source file  
param  **_FilePathInArchive**	Path as wstring to the file emplacement in the archive  
param  **_CompressionLevel**	From 0 (FAST) to 22 (MAX)  
param  **_BUFFER**		Defaut 8mb, can be modified  
return **Return** 		ADDFILE_XXXX constant representing operation state:  
ADDFILE_FILEPOINTER_NULL (Invalide FILE*), ADDFILE_FILENOTEXIST (Source file don't exist), ADDFILE_CANTOPENFILE (Source file can't be read), ADDFILE_FATALERROR (Unknown error), ADDFILE_SUCCESS (Operation success)  

> * <ins>**Create file footer identified by the MagicByte sequence. Help to know if file is complete when opening it for decompression operation**</ins>  
bool **archiveNZ_write_footer**(`FILE* _ArchiveFILE`)  
param	**_ArchiveFILE**	Pointer to a FILE* representing output archive  
return	**bool**		_True_ if write success, _False_ if failed  


> * <ins>**Write a wstring with Unicode support to the FILE* archive**</ins>  
_Writing is sequenced as follow : uint64_t (Uncompressed wstring size), uint64_t (Compressed wstring size), std::vector<std::byte> raw data_  
bool **archiveNZ_write_wstring**(`std::wstring _wstring`)  
param  **_ArchiveFILE**	Pointer to a FILE* representing output archive  
param  **_wstring**	wstring to be written  
return **Bool**		, _True_ if write success, _False_ if failed  

> * <ins>**Set the max value to be used for progression reporting.**</ins>  
_It's hard to get progression if I don't know the goal, right ? Setting the the total size of operation is mandatory._  
void **archiveNZ_write_set_max_value_for_progress**(`uint64_t _MaxValue`)  
param  **_MaxValue**	Total size of operation  
Return **None**  
  
> * <ins>**Retrieve a _ProgressReporting struct filled with percentage of progression, current position of operation, Total position (Total size of operation)**</ins>  
_ProgressReporting **archiveNZ_write_get_progress_reporting**()  
return     **_ProgressReporting** struct with progress information.  
  
> * <ins>**XXXX**</ins>  

> * <ins>**XXXX**</ins>  

> * <ins>**XXXX**</ins>  

> * <ins>**XXXX**</ins>  

> * <ins>**XXXX**</ins>  

> * <ins>**XXXX**</ins>  

### **WireHair** namespace  

***
**Enum Class and structure**  
> * <ins>**Generation error codelist**</ins>  
enum class **GenerateError** : `uint8_t`  
{ G_Success, G_CantOpenNPARFile, G_CantOpenArchiveFile, G_CantInitWirehair, G_UnknownError }  

> * <ins>**Control and repair error codelist**</ins>  
enum class **CandRError** : `uint8_t`  
{ C_CantOpenNPARFile, C_CantOpenArchiveFile, C_ArchiveIsNotSameSize, C_NeedNoRepair, C_CantCreateRepairFile, C_UnknownError, C_RepairSuccess, C_RepairFailedNotEnoughBlockToRepair }  

> * <ins>**Progression status**</ins>  
enum class **Progression** : `uint8_t`  
{ P_None, P_CreateTable, P_AnalysingFile, P_Repairing, P_Error, P_Success }  
  
> * <ins>**Structure of the parity block**</ins>  
struct **TableNPARblock**  
	std::vector<uint64_t>PacketHash Vector `with the hash of each packet`  
	uint64_t BaseOffset `Offset in parity table`  
	uint64_t BLOCKid `Id for this block`  
	uint64_t nbBlockBase `How many base block are present`  
	uint64_t nbBlockToCreate `How many block to be created based on percentage value`  
	uint64_t HashSource `Hash of the source block`  
	uint64_t HashRecovery `Hash of the recovery block`  
	uint64_t DataSize `Size of the block`  
	bool BlockCorrupted `Is the block corrupted`  
	bool needRepairing `Block need repairing (used in reparation progress independently of BlockCorrupted)`  
  
> * <ins>**Structure of the parity table**</ins>  
struct **TableNPAR**
std::vector<TableNPARblock> `Vector parity block`  
uint64_t PercentRedundancy `Percentage of redundancy`  
uint64_t kMessageBytes `Maximum size for a block`  
uint64_t kPacketSize `Size of the packet`  
uint64_t FILESize `Size of the complete file`  
   
**Function**  
> * <ins>**Set path of NPAR file and archive file**</ins>  
void **SetPATH**(`std::wstring FileToProceed`, `std::wstring FileNPAR`)  
param	**FileToProceed** Full path of the file to proceed  
param	**FileNPAR** Length of the random wstring sequence  
return **None**  

> * <ins>**Generate a given percentage of recovery block for the source file**</ins>  
GenerateError **GenerateNPARfile**(`int PercentRedundancy`)  
param	**PercentRedundancy**	Percentage of recovery block to generate basing of the source file  
return	**GenerateError** with the generation status  

> * <ins>**Return the progression of the generation operation**</ins>  
double **GenerateProgress**(`Progression& _CreateType`)  
param	**_CreateType** (OUT) Retrieve the operation step  
return	**DOUBLE** with the progresion value  

> * <ins>**Return the progression of the Control/repairing operation**</ins>  
double **ControlAndRepairProgress**(`Progression& ProgType`)  
param	**ProgType** (OUT) Retrieve the operation step  
return	**DOUBLE** with the progresion value  

> * <ins>**Control and repair if needed the file set with SetFile**</ins>  
CandRError **ControlAndRepair**()  
return **CandRError** with the control/reparation status  

> * <ins>**Retrieve the percentage of Error correction block within a NPAR file**</ins>  
uint64_t **WIREHAIR_RetrievePercentFromFile**(`std::wstring _File`)  
param **_File** NPAR file to retrieve percentage of Error correction block  
return **UINT64_T** with the percentage (Retrieve 0 if file doesn't exist or is unreadable)  