# Standard Character Set

## What is Standard Character Set??
* This are Constant Defination for Standard charactersets.
* They provides the constants for common Charset objects,like UTF-8.
* StandardCharsets class provides constants for various standard character encodings such as UTF-8,UTF-16,UTF-16BE,UTF-16LE,ISO-8859-1 (Latin-1),US- 
  ASCII.

### 1. UTF-8:
     > It is variable-length character encoding standard.
     > It represents the ASCII text.
     > It is Used for Electronic telecommunication.
### 2. UTF-16:
     > It is character encoding capable of encoding all 1,112,064 valid code points of Unicode.
     > UTF-16 is used by systems such as the Microsoft Windows, the Java programming language and JavaScript.
     > UTF-16 encodes each Unicode character using either one 16-bit code unit or two 16-bit unit codes.
### 3.UTF-16BE:
     > It Stands for Unicode Transformation Format 16 Big Endian.
     > It is a character encoding that represents each Unicode character into a 16-bit binary number.
### 4.UTF-16LE:
     > It is a character encoding capable of representing all Unicode characters using one or two 16-bit code units.
     
## Example:

import java.nio.charset.StandardCharsets;

public class Main {
  public static void main(String[] args) throws Exception {
    System.out.println(StandardCharsets.UTF_8.name());
  }

}