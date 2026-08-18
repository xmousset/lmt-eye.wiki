## Just in case.
It is always a good thing to update windows fully. Check all updates and also the "advanced optional updates".

## The video is stuttering.
Go to: settings >> sound >> all audio devices >> Kinect >> untick "enhanced sound"

## The is not displayed when starting LMT.
Download the Kinect SDK software ([Microsoft link](https://www.microsoft.com/en-us/download/details.aspx?id=44561)), install it and click on the "play" button the verify all drivers.

## How to convert a TIMESTAMP to real time ?
#### in a spreadsheet (LibreOffice, Excel...), use the following formula:
`= ( TIMESTAMP / 1000) / (24*60*60) + DATE(1970;1;1)`
#### in SQL, use the following formula:
`SELECT datetime(TIMESTAMP/1000, 'unixepoch') FROM FRAME;`
