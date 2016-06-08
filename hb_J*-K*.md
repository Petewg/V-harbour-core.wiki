[Back to Home](https://github.com/Petewg/harbour-core/wiki)    

* **hb_jsonDecode(`<cJSON>, <@xValue>` ) -> nLengthDecoded**     
decodes the `<cJSON>` encoded string into the `<xValue>` variable, passed by reference. Returns the number of processed symbols. 

* **hb_jsonEncode(`<xValue> [, <lHuman>]` ) -> cJSON**          
encodes `<xValue>` to JSON format. `<lHuman>` if set to .T., makes the output string more human-readable, (default is .F.). Code-blocks are stored as "null", object as arrays (methods are not recorded). 

* **hb_keyPut(`<nInkeyCode>`) -> NIL**    
Put an inkey code to the keyboard buffer.

* **hb_keyVal(`<nExtKey>`) -> nKeyVal | nCharVal**        

