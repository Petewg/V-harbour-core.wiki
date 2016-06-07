[Back To Home](https://github.com/Petewg/harbour-core/wiki)   
* **hb_base64Decode(`<cBase64Encoded>`) -> cDecoded**       
decodes and returns a BASE64 encoded binary or string.

* **hb_base64Encode(`<cData>, [<nLineLength>]`) -> cBase64Encoded**     
encodes data into BASE64-encoded format.

* **hb_BAt(`<cSubString>, <cString>, [<nFrom>], [<nTo>]`) -> nPosition**        

* **hb_BChar(`<nCode>`) -> cText**    
return 1 byte string with `<nCode>` value.

* **hb_BCode(`<cText>`) -> nCode**      
return value of 1-st byte in given string.

* **hb_BitAnd(`<nVal1>, <nVal2> [, <nVal3>, ... ]`) -> nResult**    
performs a bitwise AND operation, equivalent of `&` operator in `C language`.

* **hb_BitNot(`<nVal>`) -> nResult**        
returns the bitwise compliment of `<nVal>` (all bits are flipped), equivalent of `~` operator in `C` language.

* **hb_BitOr(`<nVal1>, <nVal2> [, <nVal3>, ... ]`) -> nResult**     
performs a bitwise OR operation, equivalent of `|` operator in `C` language.

* **hb_BitReset(`<nVal>, <nBit>`) -> nResult**      
returns the result of setting the bit `<nBit>` of `<nVal>` to `0`. (`<nBit>` is ZERO based).

* **hb_BitSet(`<nVal>, <nBit>`) -> nResult**       
returns the result of setting the bit `<nBit>` of `<nVal>` to `1` (`<nBit>` is ZERO based).

* **hb_BitShift(`<nVal>, <nBits>`) -> nResult**    
returns `<nVal>` shifted `<nBits>` bits positions, equivalent of `<<` and `>>` operators in `C` language. If `<nBits>` is negative, bits will be shifted to the right, otherwise bits will be shifted to the left.

* **hb_BitTest(`<nVal>, <nBit>`) -> lResult**     
returns .T. if the bit `<nBit>` in `<nVal>` is set. (`<nBit>` is ZERO based).

* **hb_BitXor(`<nVal1>, <nVal2> [, <nVal3>, ... ]`) -> nResult**     
performs a bitwise `XOR` operation, equivalent of  `^` operator in `C` language.

* **hb_BLeft(`<cString>, <nCount>`) -> cSubstring**     

* **hb_BLen(`<cText>`) -> nBytes**     
return the length of `<cText>` in bytes.

* **hb_blowfishDecrypt(`<cBfKey>, <cCipher> [, <lRaw>=.F. ]`) -> cText or NIL**     
[(ask for documentation)](https://groups.google.com/forum/#!forum/harbour-users)

* **hb_blowfishDecrypt_CFB(`<cBfKey>, <cCipher> [, <cInitSeed> ]`) -> cText or NIL**      
returns string decrypted using CFB (cipher feedback) mode or NIL on error (e.g. wrong parameters).

* **hb_blowfishEncrypt(`<cBfKey>, <cText> [, <lRaw>=.F. ]`) -> cCipher or NIL**      
[(ask for documentation)](https://groups.google.com/forum/#!forum/harbour-users)

*  **hb_blowfishEncrypt_CFB(`<cBfKey>, <cText> [, <cInitSeed> ]`) -> cCipher or NIL**      
return string encrypted using `CFB` (cipher feedback) mode or `NIL` on error (e.g. wrong parameters).

* **hb_blowfishKey(`<cPasswd>`) -> cBfKey**
[(ask for documentation)](https://groups.google.com/forum/#!forum/harbour-users)

* **hb_BPadC(`<exp>, <nLength>, [<cFillChar>]`) -> cPaddedString**   
same as 'PadC()', but binary (byte) oriented.

* **hb_BPadL(`<exp>, <nLength>, [<cFillChar>]`) -> cPaddedString**    
same as 'PadL()' (binary (byte) oriented).

* **hb_BPadR(`<exp>, <nLength>, [<cFillChar>]`) -> cPaddedString**     
same as 'PadR()' (binary (byte) oriented).

* **hb_BPeek(`<cText>, <n>`) -> nCode**       
return value of n-th byte in given string.

* **hb_BPoke(`[@]<cText>, <n>, <nVal>`) -> cText**       
change n-th byte in given string to `<nVal>` and return modified text.

* **hb_BRAt(`<cSubString>, <cString>, [<nFrom>], [<nTo>]`) -> nPosition**     

* **hb_BRight(`<cString>, <nCount>`) -> cSubstring**      

* **hb_BStuff(`<cString>, <nAt>, <nDel>, <cIns>`) -> cResult**       

* **hb_BSubStr(`<cString>, <nStart>, <nCount>`) -> cSubstring**       

* **hb_BuildDate() -> cBuildDateTime**     
returns Harbour build DateTime in the form: `MONTHNAME N YYYY HH:MM:SS` (f.e: May  5 2016 10:04:52)

* **hb_ByteSwapI(`<nValue>`) -> nNewValue**       
returns a 16 bits signed integer after swapping the two bytes of `<nValue>`, considering it as a 16 bits number.     e.g.: given a number with bytes (1,2) it will return it as (2,1).

* **hb_ByteSwapL(`<nValue>`) -> nNewValue**     
returns a 32 bits signed integer after swapping the four bytes of `<nValue>`, considering it as a 32 bits number.    e.g.: given a number with bytes (1,2,3,4) it will return it as (4,3,2,1).

* **hb_ByteSwapLL(`<nValue>`) -> nNewValue**      
same as 'hb_ByteSwapL()' but it works with 64 bits numbers.

* **hb_ByteSwapU(`<nValue>`) -> nNewValue**      
same as 'hb_ByteSwapL()' but returns a 32 bits unsigned integer.

* **hb_ByteSwapW(`<nValue>`) -> nNewValue**       
same as 'hb_ByteSwapI()' but returns a 16 bits unsigned integer. In both cases the binary representation of the returned value is exactly the same.

[Back To Home](https://github.com/Petewg/harbour-core/wiki)   