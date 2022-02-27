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
> * <ins>**XXXXXX**</ins>  
  
> * <ins>**XXXXXX**</ins>  
  
> * <ins>**XXXXXX**</ins>  
  
> * <ins>**XXXXXX**</ins>  
  
> * <ins>**XXXXXX**</ins>  
  
> * <ins>**XXXX**</ins>  

> * <ins>**XXXX**</ins>  

> * <ins>**XXXX**</ins>  

> * <ins>**XXXX**</ins>  

> * <ins>**XXXX**</ins>  

> * <ins>**XXXX**</ins>  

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