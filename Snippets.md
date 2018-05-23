
## Comment Block
This can be used to create a block of comments in the fex file. It has a clear separator before and after the comment to improve visibility


```
-*****************************************
-* Comment
-*****************************************
```

## USE Command
Use a FOCUS file from a particular location.

```
USE
  C:\dir1\dir2\car.foc AS CAR
END
```

## USE/CREATE 
This is used to create a FOCUS file in a particular location. 

```
USE 
  c:\dir1\dir2\NewCar.foc NEW AS CAR
END
CREATE FILE CAR
-RUN
```

## CREATE
This is used to create a FOCUS file in the default location. 

```
CREATE FILE CAR
```

## DEFINE
Create Virtual fields. 

```
DEFINE FILE CAR 
   COUNTRYCAR/A100 = COUNTRY | ' and ' | CAR;
END
```

## TABLE 

```
TABLE FILE CAR
SUM SALES
BY COUNTRY
END
```

## FILEDEF

```
FILEDEF MASTERDTA DISK D:\dir1\dir2\dir3\FILENAME.csv
```

### FILEDEF/CLEAR
Clear existing allocation and Create a new allocation 

```
FILEDEF MASTERDTA CLEAR
FILEDEF MASTERDTA DISK D:\dir1\dir2\dir3\FILENAME.csv
```

