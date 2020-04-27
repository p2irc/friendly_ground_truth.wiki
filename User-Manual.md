# User Manual

First, please install the software if you have not already.  See [Installation](https://github.com/KyleS22/friendly_ground_truth/wiki/Installation) for details.

# User Interface
This section will walk you through every button and menu in the interface, and what it does.

![Initial Interface](https://github.com/KyleS22/friendly_ground_truth/blob/master/doc/images/initial_interface.png)

## File Menu
The file menu is how you deal with files.  In this case, there are really only two actions you can take: loading an image, or saving the annotations you have worked so hard on.  Both options in the menu will open up a standard file browser.  

When loading an image, pay attention to the file type at the bottom.  You can only open '.tif', '.tiff', or '.png' images at the moment.  Select the type appropriate for your images.  Once the image loads, a small patch of the image will be displayed in the main window, probably with some red parts on it.  The annotation tool works by displaying small parts of the image and allowing you to edit them separately from the rest of the image, meaning you spend less time zooming and scrolling and getting lost in a huge image.  The red parts of the displayed image are what have been determined to be foreground in the image.  When you first load an image, an initial guess is made to make it easier to see where foreground might be.  Usually, adjustments need to be made.

When saving the annotations, you must select a FOLDER to store the annotations in.  The program will automatically name the annotation files and store them in the selected folder.  Two files are produced, a '.png' file for the binary mask, and a '.npy' file containing labels for the annotated landmarks.

## Help
The help menu contains two options.  The first displays an about page that tells you the version number and links to manuals and bug reports.  This window will tell you if there is a new version available for download.

The second option displays keyboard shortcuts for all of the tools.

![Keyboard Shortcuts](https://github.com/KyleS22/friendly_ground_truth/blob/master/doc/images/keyboard_shortcuts.png)

## The Toolbar
The toolbar contains all of the tools you need to annotate an image.

### Threshold tool ![Threshold Icon](https://github.com/KyleS22/friendly_ground_truth/blob/master/friendly_ground_truth/view/icons/1x/baseline_tune_black_18dp.png)

The threshold tool allows you to adjust the overall threshold of the current patch.  This is useful when there is a clear split between the foreground and background.  The initial guess might be close, but you will often need to adjust it.  

Activate the threshold tool by pressing the threshold icon (or 't' on the keyboard).  Scrolling the mouse-wheel up will decrease the threshold (add more red pixels), and scrolling down will increase the threshold (remove red pixels)

Before Threshold Adjust:
![Threshold Before](https://github.com/KyleS22/friendly_ground_truth/blob/master/doc/images/initial_thresh.png)

Scrolling Up:
![Thresh Up](https://github.com/KyleS22/friendly_ground_truth/blob/master/doc/images/thresh_scroll_up.png)

Scrolling Down:
![Thresh Down](https://github.com/KyleS22/friendly_ground_truth/blob/master/doc/images/thresh_scroll_down.png)


### Add and Remove Region Brushes ![Add Region Brush](https://github.com/KyleS22/friendly_ground_truth/blob/master/friendly_ground_truth/view/icons/1x/baseline_add_circle_outline_black_18dp.png) ![Remove Region Brush](https://github.com/KyleS22/friendly_ground_truth/blob/master/friendly_ground_truth/view/icons/1x/baseline_remove_circle_outline_black_18dp.png)

The add and remove region brushes are used to add more detail when the threshold tool isn't enough.  The add region brush ('a' on the keyboard) will add a circular region to the foreground (making it red), and the remove region brush ('r' on the keyboard) does the opposite.  Simply click where you want to paint.  Use the mouse-wheel to increase or decrease the brush radius as needed.

Before:
![Before](https://github.com/KyleS22/friendly_ground_truth/blob/master/doc/images/brushes_before.png)

Adding some regions:
![Add](https://github.com/KyleS22/friendly_ground_truth/blob/master/doc/images/brushes_add.png)

Removing some regions:
![Remove](https://github.com/KyleS22/friendly_ground_truth/blob/master/doc/images/brushes_remove.png)

### Zoom Tool ![Zoom Tool](https://github.com/KyleS22/friendly_ground_truth/blob/master/friendly_ground_truth/view/icons/1x/baseline_zoom_out_black_18dp.png)

The zoom tool ('z' on the keyboard) allows you to pan and zoom on the image to get at smaller details in the image.  Use the mouse-wheel to zoom in or out, and click-and-drag the image to pan.

Right click the mouse to reset the zoom to the original size and position.

### Flood Fill Tools ![Flood Add](https://github.com/KyleS22/friendly_ground_truth/blob/master/friendly_ground_truth/view/icons/1x/sharp_gps_fixed_black_18dp.png) ![Flood Remove](https://github.com/KyleS22/friendly_ground_truth/blob/master/friendly_ground_truth/view/icons/1x/sharp_gps_not_fixed_black_18dp.png)

Usually, the brush tools are not accurate enough to capture small details.  This is where the flood fill tools are useful.  The flood add tool ('f' on the keyboard) will add pixels to the foreground that are similar to a selected pixel, within a certain tolerance.  The flood remove tool ('l' on the keyboard) does the opposite.

With the flood add tool selected, select a pixel that you want to be foreground, then use the mouse-wheel to increase or decrease the tolerance to select more pixels in the area.

Adding with low tolerance:
![Low Tolerance Add](https://github.com/KyleS22/friendly_ground_truth/blob/master/doc/images/flood_add_low.png)

Increasing the tolerance:
![High tolerance Add](https://github.com/KyleS22/friendly_ground_truth/blob/master/doc/images/flood_add_high.png)

### No Root Tool ![No Root Tool](https://github.com/KyleS22/friendly_ground_truth/blob/master/friendly_ground_truth/view/icons/1x/baseline_cancel_black_18dp.png)

The no root tool ('x' on the keyboard) is useful for patches where no foreground pixels are present.  Simply press this button to remove all foreground (red pixels) from the mask. 

Before:
![Before No Root](https://github.com/KyleS22/friendly_ground_truth/blob/master/doc/images/no_root_before.png)

After:
![After No Root](https://github.com/KyleS22/friendly_ground_truth/blob/master/doc/images/no_root_after.png)

### Previous and Next Patch Buttons ![Prev Patch](https://github.com/KyleS22/friendly_ground_truth/blob/master/friendly_ground_truth/view/icons/1x/baseline_skip_previous_black_18dp.png) ![Next Patch](https://github.com/KyleS22/friendly_ground_truth/blob/master/friendly_ground_truth/view/icons/1x/baseline_skip_next_black_18dp.png)

The previous (left-arrow on the keyboard) and next (right-arrow on the keyboard) allow you to navigate between patches of the image.  Generally, you would annotate a patch, and the move to the next one.  When there are no more patches, a prompt will appear asking if you would like to save the annotations, and then you are done!

### Add Tip Tool ![Add Tip](https://github.com/KyleS22/friendly_ground_truth/blob/master/friendly_ground_truth/view/icons/1x/baseline_keyboard_arrow_down_green_18dp.png)

The add tip tool ('v' on the keyboard) allows you to mark a point on the image as a root tip.  Simply select the point that you want to mark, and it will appear as a green point.  

NOTE: The pixels you select must already be marked as foreground (must be red pixels).  Background pixels cannot be selected.

![Add Tip](https://github.com/KyleS22/friendly_ground_truth/blob/master/doc/images/add_tip.png)

### Add Branching ![Add Branch](https://github.com/KyleS22/friendly_ground_truth/blob/master/friendly_ground_truth/view/icons/1x/baseline_call_split_orange_18dp.png)


The add branching tool ('b' on the keyboard) works the same as the Add Tip Tool.

### Add Crossing ![Add Cross](https://github.com/KyleS22/friendly_ground_truth/blob/master/friendly_ground_truth/view/icons/1x/baseline_local_hospital_blue_18dp.png)

The add crossing tool ('c' on the keyboard) works the same as the Add Tip Tool

### Remove Landmark ![Remove Landmark](https://github.com/KyleS22/friendly_ground_truth/blob/master/friendly_ground_truth/view/icons/1x/baseline_remove_circle_outline_red_18dp.png)

The remove landmark tool ('n' on the keyboard) works as a brush.  Paint on the points (made by the add tip, add branch, and add crossing tools) that you want to remove.  Use the mouse-wheel to adjust the brush size.