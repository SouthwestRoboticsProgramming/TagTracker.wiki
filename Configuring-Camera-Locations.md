Every robot should have a unique `cameras.json` file to describe where the cameras are on the robot. The formatting is listed below

``` json
{
    "cameras" : [
        
        {
            "name": "USB Webcam", -> Can be anything, used for logging
            "type": "Small_USB_Camera", -> Must match a camera type in the directory `camera_params/`
            "port": 2, -> Port recognized by OpenCV, use the `tools/camera_port_scanner.py` script to get IDs
            "robot_pose": [ -> Transform matrix to describe camera location relative to robot origin in meters. <br>
Only edit the values listed as 0's
                [1, 0, 0, `X`],
                [0, -1, 0, `Y`],
                [0, 0, -1, `Z`],
                [0, 0, 0, 1] -> The center of this matrix is a rotation matrix. More information can be found on this [here](https://en.wikipedia.org/wiki/Rotation_matrix)
            ]
        }
    ]
}
```