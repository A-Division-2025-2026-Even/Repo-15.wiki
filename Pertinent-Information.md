<!DOCTYPE html>
<html>
<head>
    <title>Coin Sorting Table</title>
    <style>
        body {
            margin: 0;
            background: #1e1e1e;
            font-family: Arial, sans-serif;
            color: #e0e0e0;
        }

        .container {
            width: 95%;
            margin: 40px auto;
        }

        table {
            width: 100%;
            border-collapse: collapse;
        }

        th {
            text-align: left;
            font-size: 22px;
            padding: 20px;
            border-bottom: 1px solid #444;
        }

        td {
            padding: 25px 20px;
            vertical-align: top;
            border-bottom: 1px solid #333;
            font-size: 20px;
            line-height: 1.5;
        }

        tr:hover {
            background-color: #2a2a2a;
        }

        a {
            color: #dcdcdc;
            text-decoration: none;
            border-bottom: 1px dotted #888;
        }

        a:hover {
            color: #ffffff;
            border-bottom: 1px solid #fff;
        }

        .arrow {
            font-size: 18px;
            margin-left: 5px;
        }
    </style>
</head>
<body>

<div class="container">
    <table>
        <tr>
            <th>Sl. No.</th>
            <th>Electronics Components</th>
            <th>Mechanical Components</th>
            <th>Mechanism / Working Principle</th>
            <th>Links</th>
        </tr>

        <tr>
            <td>1</td>
            <td>Arduino Uno, IR Sensor</td>
            <td>Hopper, Inclined Track</td>
            <td>Coins fall from hopper and move along a sloped track using gravity</td>
            <td>
                <a href="https://example.com/hopper">
                    https://example.com/hopper
                    <span class="arrow">↗</span>
                </a>
            </td>
        </tr>

        <tr>
            <td>2</td>
            <td>IR Break Beam Sensor</td>
            <td>Coin Guide Path</td>
            <td>Sensor detects each coin passing and sends signal to controller</td>
            <td>
                <a href="https://example.com/ir-sensor">
                    https://example.com/ir-sensor
                    <span class="arrow">↗</span>
                </a>
            </td>
        </tr>

        <tr>
            <td>3</td>
            <td>RGB Color Sensor / Camera</td>
            <td>Sorting Gates</td>
            <td>Color/size of coin is detected and classified</td>
            <td>
                <a href="https://example.com/color-sensor">
                    https://example.com/color-sensor
                    <span class="arrow">↗</span>
                </a>
            </td>
        </tr>

        <tr>
            <td>4</td>
            <td>Servo Motor, LCD Display</td>
            <td>Collection Boxes</td>
            <td>Servo directs coins into correct bins and display shows count</td>
            <td>
                <a href="https://example.com/servo">
                    https://example.com/servo
                    <span class="arrow">↗</span>
                </a>
            </td>
        </tr>

    </table>
</div>

</body>
</html>