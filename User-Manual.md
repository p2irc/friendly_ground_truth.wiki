# User Manual
## Table of Contents
- [Interface](#User-Interface)
- [File Menu](#File-Menu)
- [Help](#Help)
- [The Info Panel](#The-Info-Panel)
- [The Toolbar](#The-Toolbar)
  - [Threshold Tool](#Threshold-Tool) 
  - [Region Brushes](#Add-and-Remove-Region-Brushes)
  - [Flood Fill Tools](#Flood-Fill-Tools)
  - [No Root Tool](#No-Root-Tool)
  - [Previous and Next Patch](#Previous-and-Next-Patch-Buttons)
  - [Panning and Zooming](#Panning-and-Zooming)
  - [Undo and Redo](#Undo-and-Redo)

First, please install the software if you have not already.  See [Installation](https://github.com/KyleS22/friendly_ground_truth/wiki/Installation) for details.

## User Interface
This section will walk you through every button and menu in the interface, and what it does.

![Initial Interface](https://github.com/KyleS22/friendly_ground_truth/blob/master/docs/images/initial_interface.png)

## File Menu
The file menu is how you deal with files.  In this case, there are really only two actions you can take: loading an image, or saving the annotations you have worked so hard on.  Both options in the menu will open up a standard file browser.  

When loading an image, pay attention to the file type at the bottom.  You can only open '.tif', '.tiff', or '.png' images at the moment.  Select the type appropriate for your images.  Once the image loads, a small patch of the image will be displayed in the main window, probably with some red parts on it.  The annotation tool works by displaying small parts of the image and allowing you to edit them separately from the rest of the image, meaning you spend less time zooming and scrolling and getting lost in a huge image.  The red parts of the displayed image are what have been determined to be foreground in the image.  When you first load an image, an initial guess is made to make it easier to see where foreground might be.  Usually, adjustments need to be made.

When saving the annotations, you must select a FOLDER to store the annotations in.  The program will automatically name the annotation files and store them in the selected folder.  Two files are produced, a '.png' file for the binary mask, and a '.npy' file containing labels for the annotated landmarks.

### Loading Existing Masks 
If the image you want to annotate has an existing mask, you can load that mask into the program for further editing.  First, load an image the normal way, then select 'Load Existing Mask' from the file menu, and choose the corresponding mask file.  The name of the mask must match the name of the original image to be loaded, but may contain an additional '_mask' suffix.  For example, the mask file '1-1-111_mask.png' can be loaded for the image file '1-1-111.tif'.  

## View
The view menu provides options for configuring the interface.  The preview drop-down allows you to select a setting for the image preview window: docked, floating, or hidden. 

## Help
The help menu contains two options.  The first displays an about page that tells you the version number and links to manuals and bug reports.  This window will tell you if there is a new version available for download.

The second option displays keyboard shortcuts for all of the tools.

![Keyboard Shortcuts](https://github.com/KyleS22/friendly_ground_truth/blob/master/docs/images/keyboard_shortcuts.png)

## The Info Panel

The info panel sits at the bottom of the window and displays the current properties of the selected tool.  If no tool is selected, it will display "No Tool Selected".

## The Preview Window
The preview window shows the entire image with the current annotation mask on top.  This window can be panned and zoomed using the mouse.  Clicking inside any patch will navigate the patch view to that patch for easy editing.

Floating Preview:
![Floating Preview](https://github.com/KyleS22/friendly_ground_truth/blob/master/docs/images/preview_window.png)

Docked Preview:
![Docked Preview](https://github.com/KyleS22/friendly_ground_truth/blob/master/docs/images/docked_preview_window.png)

## The Patch View
The patch view is where you will do most of the annotations.  It is the main view of the interface, and displays the current patch which you can annotate.  Surrounding patches are also displayed, but are greyed out and cannot be edited.

![Patch View](https://github.com/KyleS22/friendly_ground_truth/blob/master/docs/images/patch_view.png)


## The Toolbar
The toolbar contains all of the tools you need to annotate an image.   At any time, the selected tool can be adjusted using the info panel at the bottom of the screen, by holding down the `CTRL` key and scrolling the mouse wheel, or by `CTRL +` or `CTRL -`.

### Threshold Tool 
![Threshold Icon](https://github.com/KyleS22/friendly_ground_truth/blob/master/friendly_ground_truth/view/icons/1x/baseline_tune_black_18dp.png)

The threshold tool allows you to adjust the overall threshold of the current patch.  This is useful when there is a clear split between the foreground and background.  The initial guess might be close, but you will often need to adjust it.  

Activate the threshold tool by pressing the threshold icon (or 't' on the keyboard).  Holding down `CTRL` and scrolling the mouse-wheel up will decrease the threshold (add more red pixels), and scrolling down will increase the threshold (remove red pixels)

Before Threshold Adjust:
![Threshold Before](https://github.com/KyleS22/friendly_ground_truth/blob/master/docs/images/initial_thresh.png)

Scrolling Up:
![Thresh Up](https://github.com/KyleS22/friendly_ground_truth/blob/master/docs/images/thresh_scroll_up.png)

Scrolling Down:
![Thresh Down](https://github.com/KyleS22/friendly_ground_truth/blob/master/docs/images/thresh_scroll_down.png)


### Add and Remove Region Brushes 
![Add Region Brush](https://github.com/KyleS22/friendly_ground_truth/blob/master/friendly_ground_truth/view/icons/1x/baseline_add_circle_outline_black_18dp.png) ![Remove Region Brush](https://github.com/KyleS22/friendly_ground_truth/blob/master/friendly_ground_truth/view/icons/1x/baseline_remove_circle_outline_black_18dp.png)

The add and remove region brushes are used to add more detail when the threshold tool isn't enough.  The add region brush ('a' on the keyboard) will add a circular region to the foreground (making it red), and the remove region brush ('r' on the keyboard) does the opposite.  Simply click where you want to paint.  Use `CTRL mouse-wheel` to increase or decrease the brush radius as needed.

Before:
![Before](https://github.com/KyleS22/friendly_ground_truth/blob/master/docs/images/brushes_before.png)

Adding some regions:
![Add](https://github.com/KyleS22/friendly_ground_truth/blob/master/docs/images/brushes_add.png)

Removing some regions:
![Remove](https://github.com/KyleS22/friendly_ground_truth/blob/master/docs/images/brushes_remove.png)

### Flood Fill Tools 
![Flood Add](https://github.com/KyleS22/friendly_ground_truth/blob/master/friendly_ground_truth/view/icons/1x/sharp_gps_fixed_black_18dp.png) ![Flood Remove](https://github.com/KyleS22/friendly_ground_truth/blob/master/friendly_ground_truth/view/icons/1x/sharp_gps_not_fixed_black_18dp.png)

Usually, the brush tools are not accurate enough to capture small details.  This is where the flood fill tools are useful.  The flood add tool ('f' on the keyboard) will add pixels to the foreground that are similar to a selected pixel, within a certain tolerance.  The flood remove tool ('l' on the keyboard) does the opposite.

With the flood add tool selected, select a pixel that you want to be foreground, then hold down `CTRL` and use the mouse-wheel (or the info panel at the bottom, or `CTRL +/-` ) to increase or decrease the tolerance to select more pixels in the area.

Adding with low tolerance:
![Low Tolerance Add](https://github.com/KyleS22/friendly_ground_truth/blob/master/docs/images/flood_add_low.png)

Increasing the tolerance:
![High tolerance Add](https://github.com/KyleS22/friendly_ground_truth/blob/master/docs/images/flood_add_high.png)

### No Root Tool 
![No Root Tool](https://github.com/KyleS22/friendly_ground_truth/blob/master/friendly_ground_truth/view/icons/1x/baseline_cancel_black_18dp.png)

The no root tool ('x' on the keyboard) is useful for patches where no foreground pixels are present.  Simply press this button to remove all foreground (red pixels) from the mask.  This will automatically move you to the next patch. 

### Previous and Next Patch Buttons 
![Prev Patch](https://github.com/KyleS22/friendly_ground_truth/blob/master/friendly_ground_truth/view/icons/1x/baseline_skip_previous_black_18dp.png) ![Next Patch](https://github.com/KyleS22/friendly_ground_truth/blob/master/friendly_ground_truth/view/icons/1x/baseline_skip_next_black_18dp.png)

The previous (left-arrow on the keyboard) and next (right-arrow on the keyboard) allow you to navigate between patches of the image.  Generally, you would annotate a patch, and the move to the next one.  When there are no more patches, a prompt will appear asking if you would like to save the annotations, and then you are done!

### Panning and Zooming
At any point the current image can be panned by either clicking the mouse-wheel in and dragging the mouse, or by left clicking and dragging.

Zooming can be done at any time by scrolling the mouse-wheel, or by `+/-`.

### Undo and Redo 
![Undo](https://github.com/KyleS22/friendly_ground_truth/blob/master/friendly_ground_truth/view/icons/1x/baseline_undo_black_18dp.png) ![Redo](https://github.com/KyleS22/friendly_ground_truth/blob/master/friendly_ground_truth/view/icons/1x/baseline_redo_black_18dp.png)

You can undo any operation by pressing the undo button, or using `CTRL-Z`.  There is an undo history of the last 20 events.

Redo (`CTRL-R`) can be used to re-do an undone event.
