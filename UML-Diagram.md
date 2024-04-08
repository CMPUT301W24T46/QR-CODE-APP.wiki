Legend:
    - Model: Red
    - View: Blue
    - Controller: Green
    - Others: Black
![CMPUT301 Project UML](https://github.com/CMPUT301W24T46/QR-CODE-APP/assets/113158044/2b92d89b-01f5-4dd4-ab71-76a11f584cb5)

- QrCodeRealTimeScan: Uses the phone camera or computer webcam to scan for real time QRcode. Works for both sign up and checkIn. 
- QRCodeScannerActivity: Static scan for QRCode that is stored in the phone image gallery, this QRcode only works for CheckIn. 
- QRCodeReuseActivity: Can use any QRCode found online to bond it to the current event, if the QRCode that got scanned is currently bonded to another event then it will not work. 