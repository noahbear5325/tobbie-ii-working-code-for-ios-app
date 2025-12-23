# tobbie-ii-working-code-for-ios-app
If you have recently purchased a tobbie-ii and you would like to get it to work on your iphone and its app... if you would like to use this robot, dont bother with the code "cause it does not work lol" so i have created a code that makes it work with your app, just simply download this code to your micro bit and connect and let the fun begin

code to paste |
              |

// When Bluetooth connects, show a face
bluetooth.onBluetoothConnected(function () {
    basic.showLeds(`
        . . . . .
        . # . # .
        . . . . .
        # . . . #
        . # # # .
        `)
})
bluetooth.onUartDataReceived(serial.delimiters(Delimiters.NewLine), function () {
    RX_Data = bluetooth.uartReadUntil(serial.delimiters(Delimiters.NewLine))
    // 1) Face data starting with C and total length 11
    if (RX_Data.charAt(0) == "C" && RX_Data.length == 11) {
        basic.clearScreen()
        TobbieII.drawface(RX_Data)
    } else {
        // 2) Message prefixed with Z: show text, then border
        if (RX_Data.charAt(0) == "Z") {
            RX_Data = RX_Data.substr(1, RX_Data.length - 1)
            basic.showString(RX_Data)
            basic.clearScreen()
            // border
            led.plot(0, 1)
            led.plot(0, 2)
            led.plot(0, 3)
            led.plot(1, 0)
            led.plot(1, 4)
            led.plot(2, 0)
            led.plot(2, 4)
            led.plot(3, 0)
            led.plot(3, 4)
            led.plot(4, 1)
            led.plot(4, 2)
            led.plot(4, 3)
        } else {
            // 3) Command codes
            if (RX_Data.length == 2) {
                // Movement / simple commands
                if (RX_Data.compare("A4") == 0) {
                    basic.clearScreen()
                    TobbieII.stopturn()
                    TobbieII.stopwalk()
                    // border
                    led.plot(0, 1)
                    led.plot(0, 2)
                    led.plot(0, 3)
                    led.plot(1, 0)
                    led.plot(1, 4)
                    led.plot(2, 0)
                    led.plot(2, 4)
                    led.plot(3, 0)
                    led.plot(3, 4)
                    led.plot(4, 1)
                    led.plot(4, 2)
                    led.plot(4, 3)
                } else if (RX_Data.compare("A5") == 0) {
                    basic.clearScreen()
                    TobbieII.stopwalk()
                    TobbieII.rightward()
                    led.plot(0, 2)
                    led.plot(1, 1)
                    led.plot(1, 3)
                    led.plot(2, 0)
                    led.plot(2, 4)
                } else if (RX_Data.compare("A3") == 0) {
                    basic.clearScreen()
                    TobbieII.stopwalk()
                    TobbieII.leftward()
                    led.plot(2, 0)
                    led.plot(2, 4)
                    led.plot(3, 1)
                    led.plot(3, 3)
                    led.plot(4, 2)
                } else if (RX_Data.compare("B0") == 0) {
                    // NOTE: changed "B00" to "B0" to match length == 2
                    basic.clearScreen()
                    led.plot(2, 1)
                    led.plot(0, 2)
                    led.plot(1, 2)
                    led.plot(2, 2)
                    led.plot(3, 2)
                    led.plot(4, 2)
                    led.plot(2, 3)
                } else if (RX_Data.compare("A7") == 0) {
                    TobbieII.backward()
                    TobbieII.stopturn()
                    basic.clearScreen()
                    led.plot(0, 2)
                    led.plot(1, 1)
                    led.plot(2, 0)
                    led.plot(3, 1)
                    led.plot(4, 2)
                } else if (RX_Data.compare("A1") == 0) {
                    TobbieII.forward()
                    TobbieII.stopturn()
                    basic.clearScreen()
                    led.plot(0, 2)
                    led.plot(1, 3)
                    led.plot(2, 4)
                    led.plot(3, 3)
                    led.plot(4, 2)
                } else if (RX_Data.compare("A8") == 0) {
                    TobbieII.backward()
                    TobbieII.leftward()
                    basic.clearScreen()
                    led.plot(0, 0)
                    led.plot(1, 0)
                    led.plot(2, 0)
                    led.plot(3, 0)
                    led.plot(0, 1)
                    led.plot(1, 1)
                    led.plot(0, 2)
                    led.plot(2, 2)
                    led.plot(0, 3)
                    led.plot(3, 3)
                } else if (RX_Data.compare("A6") == 0) {
                    TobbieII.backward()
                    TobbieII.rightward()
                    basic.clearScreen()
                    led.plot(1, 0)
                    led.plot(2, 0)
                    led.plot(3, 0)
                    led.plot(4, 0)
                    led.plot(3, 1)
                    led.plot(4, 1)
                    led.plot(2, 2)
                    led.plot(4, 2)
                    led.plot(1, 3)
                    led.plot(4, 3)
                } else if (RX_Data.compare("A0") == 0) {
                    TobbieII.forward()
                    TobbieII.leftward()
                    basic.clearScreen()
                    led.plot(1, 1)
                    led.plot(4, 1)
                    led.plot(2, 2)
                    led.plot(4, 2)
                    led.plot(3, 3)
                    led.plot(4, 3)
                    led.plot(1, 4)
                    led.plot(2, 4)
                    led.plot(3, 4)
                    led.plot(4, 4)
                } else if (RX_Data.compare("A2") == 0) {
                    TobbieII.forward()
                    TobbieII.rightward()
                    basic.clearScreen()
                    led.plot(0, 1)
                    led.plot(3, 1)
                    led.plot(0, 2)
                    led.plot(2, 2)
                    led.plot(0, 3)
                    led.plot(1, 3)
                    led.plot(0, 4)
                    led.plot(1, 4)
                    led.plot(2, 4)
                    led.plot(3, 4)
                } else {
                    // Unknown 2-char command
                    TobbieII.stopwalk()
                    TobbieII.stopturn()
                    basic.clearScreen()
                    // border
                    led.plot(0, 1)
                    led.plot(0, 2)
                    led.plot(0, 3)
                    led.plot(1, 0)
                    led.plot(1, 4)
                    led.plot(2, 0)
                    led.plot(2, 4)
                    led.plot(3, 0)
                    led.plot(3, 4)
                    led.plot(4, 1)
                    led.plot(4, 2)
                    led.plot(4, 3)
                }
            } else if (RX_Data.length == 3) {
                // Face patterns C01..C08 etc.
                if (RX_Data.compare("C01") == 0) {
                    basic.clearScreen()
                    led.plot(1, 1)
                    led.plot(3, 1)
                    led.plot(0, 3)
                    led.plot(1, 4)
                    led.plot(2, 4)
                    led.plot(3, 4)
                    led.plot(4, 3)
                } else if (RX_Data.compare("C02") == 0) {
                    basic.clearScreen()
                    led.plot(1, 1)
                    led.plot(3, 1)
                    led.plot(0, 4)
                    led.plot(1, 3)
                    led.plot(2, 3)
                    led.plot(3, 3)
                    led.plot(4, 4)
                } else if (RX_Data.compare("C03") == 0) {
                    basic.clearScreen()
                    led.plot(1, 1)
                    led.plot(3, 1)
                    led.plot(0, 4)
                    led.plot(1, 3)
                    led.plot(2, 4)
                    led.plot(3, 3)
                    led.plot(4, 4)
                } else if (RX_Data.compare("C04") == 0) {
                    basic.clearScreen()
                    led.plot(0, 0)
                    led.plot(4, 0)
                    led.plot(1, 1)
                    led.plot(3, 1)
                    led.plot(0, 3)
                    led.plot(1, 3)
                    led.plot(2, 3)
                    led.plot(3, 3)
                    led.plot(4, 3)
                    led.plot(0, 4)
                    led.plot(2, 4)
                    led.plot(4, 4)
                } else if (RX_Data.compare("C05") == 0) {
                    basic.clearScreen()
                    led.plot(0, 1)
                    led.plot(1, 1)
                    led.plot(3, 1)
                    led.plot(4, 1)
                    led.plot(1, 3)
                    led.plot(2, 3)
                    led.plot(3, 3)
                } else if (RX_Data.compare("C06") == 0) {
                    basic.clearScreen()
                    led.plot(1, 0)
                    led.plot(3, 0)
                    led.plot(2, 2)
                    led.plot(1, 3)
                    led.plot(3, 3)
                    led.plot(2, 4)
                } else if (RX_Data.compare("C07") == 0) {
                    basic.clearScreen()
                    led.plot(0, 0)
                    led.plot(4, 0)
                    led.plot(0, 2)
                    led.plot(1, 2)
                    led.plot(2, 2)
                    led.plot(3, 2)
                    led.plot(4, 2)
                    led.plot(3, 3)
                    led.plot(4, 3)
                    led.plot(3, 4)
                    led.plot(4, 4)
                } else if (RX_Data.compare("C08") == 0) {
                    basic.clearScreen()
                    led.plot(1, 0)
                    led.plot(3, 0)
                    led.plot(0, 1)
                    led.plot(1, 1)
                    led.plot(2, 1)
                    led.plot(3, 1)
                    led.plot(4, 1)
                    led.plot(0, 2)
                    led.plot(1, 2)
                    led.plot(2, 2)
                    led.plot(3, 2)
                    led.plot(4, 2)
                    led.plot(1, 3)
                    led.plot(2, 3)
                    led.plot(3, 3)
                    led.plot(2, 4)
                } else {
                    // Unknown 3-char code, generic pattern
                    basic.clearScreen()
                    led.plot(1, 0)
                    led.plot(2, 0)
                    led.plot(3, 0)
                    led.plot(0, 1)
                    led.plot(2, 1)
                    led.plot(4, 1)
                    led.plot(0, 2)
                    led.plot(1, 2)
                    led.plot(2, 2)
                    led.plot(3, 2)
                    led.plot(4, 2)
                    led.plot(1, 3)
                    led.plot(2, 3)
                    led.plot(3, 3)
                    led.plot(1, 4)
                    led.plot(2, 4)
                    led.plot(3, 4)
                }
            }
        }
    }
})
let RX_Data = ""
// Start the UART service so phone apps can talk to it
bluetooth.startUartService()
// Initial setup after start
bluetooth.startUartService()
TobbieII.stopwalk()
TobbieII.stopturn()
RX_Data = ""
basic.showLeds(`
    # # . # #
    # # . # #
    . . . . .
    . # # # .
    . # # # .
    `)
