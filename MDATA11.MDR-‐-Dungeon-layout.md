Mdata11 data format (Map File)  

Each record is 20 bytes wide.  

[Data types](https://github.com/Vanderbull/depthofdejenol/wiki/VB-Datatypes)

File Header  
Number of Levels : Word  

Offset Records (occurs number of levels times)  
Record Number : start of data for level x : Word  

Level Header Record 1  
X-dimension : Word  
Y-dimension : Word  
Level Number : Word  
Number of Areas : Word  
Number Of chutes : Word  
Number Of Teleports : Word  

Room Data Records Level 1 (Occurs 900 times)  
Area Number : Word  
BitMask : Currency  

Monster Lair Header Level 1  
Number Of Lairs : Word  

Monster Lairs Level 1 (Occurs 200 times)  
Monster Type : LongWord  
Laired Monster ID : Word (Reference to monster file)  

Teleporter Header Level 1  
Number of Teleports : Word  

Teleporters Level 1 (Occurs number of teleporters times)  
X : Word  
Y : Word  
Dest X : Word  
Dest Y : Word  
Dest Z : Word  

x,y specify location of teleport, dest x, y, z specifies where teleports to, set dest x, y, z to all 0's to have a random teleporter  

Chute Header Level 1  
Number Of Chutes : Word  

Chutes Level 1 (Occurs number of chutes times)  
X : Word  
Y : Word  
Number Of Levels To Drop : Word  

Level Header Record 2  


1. File Header

Read the very first field to determine the loop count for the next section.

    Read a Word (2 bytes): Number of Levels (Nlevels​)

    Total Bytes Read: 2

2. Offset Records (Level Offsets)

Loop Nlevels​ times to read the starting position of the data for each level.

    Loop i=1 to Nlevels​:

        Read a Word (2 bytes): Record Number (Level i Start)

    Total Bytes Read: 2+(Nlevels​×2)

3. Level Data (Loop Over Nlevels​)

This is the main loop where you process the data for each level.

A. Seek to Level Start

Before parsing Level i's data, use the Record Number value you read in Section 2 for Level i and multiply it by the 20-byte record width to get the byte offset. Use this offset to seek your file pointer to the start of the level's data.

B. Level Header Record 1

Read the fixed-size level dimensions and parameters.

    Read a Word (2 bytes): X-dimension

    Read a Word (2 bytes): Y-dimension

    Read a Word (2 bytes): Level Number

    Read a Word (2 bytes): Number of Areas

    Read a Word (2 bytes): Number Of Chutes (Nchutes​)

    Read a Word (2 bytes): Number Of Teleports (Nteleports​)

    Total Bytes Read: 12

C. Room Data Records Level 1

This is a fixed-size array of 900 records, each 20 bytes wide.

    Loop j=1 to 900:

        Read a Word (2 bytes): Area Number

        Read 18 bytes (explicitly): BitMask (The size is 18 to ensure the record is 20 bytes wide).

    Total Bytes Read: 12+(900×20)

D. Monster Lair Header Level 1

    Read a Word (2 bytes): Number Of Lairs (Nlairs​)

E. Monster Lairs Level 1

This is a fixed-size array of 200 records.

    Loop k=1 to 200:

        Read a LongWord (4 bytes): Monster Type

        Read a Word (2 bytes): Laired Monster ID

    Total Bytes Read: ...+2+(200×6)

F. Teleporter Header Level 1

    Read a Word (2 bytes): Number of Teleports (This should equal Nteleports​ from the Level Header)

G. Teleporters Level 1

This is a variable-size array, looping Nteleports​ times.

    Loop l=1 to Nteleports​:

        Read a Word (2 bytes): X

        Read a Word (2 bytes): Y

        Read a Word (2 bytes): Dest X

        Read a Word (2 bytes): Dest Y

        Read a Word (2 bytes): Dest Z

    Total Bytes Read: ...+2+(Nteleports​×10)

H. Chute Header Level 1

    Read a Word (2 bytes): Number Of Chutes (This should equal Nchutes​ from the Level Header)

I. Chutes Level 1

This is a variable-size array, looping Nchutes​ times.

    Loop m=1 to Nchutes​:

        Read a Word (2 bytes): X

        Read a Word (2 bytes): Y

        Read a Word (2 bytes): Number Of Levels To Drop

    Total Bytes Read: ...+2+(Nchutes​×6)