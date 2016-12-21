[[images/libnoise.png]]

# Tutorial 1: Including the libnoise library

In this tutorial, you'll learn how to include the libnoise library into
your own development projects.

## Using libnoise with Microsoft Visual C++

**Note:** This section of the tutorial assumes that you're developing
with Microsoft Visual C++ 5 included with Microsoft Visual Studio 97,
although it should not be difficult to adapt these instructions for use
with other versions of Visual C++.

Before running this tutorial, make sure you've done the following tasks:

1.  You've created an empty directory that will contain the libnoise
    headers and binaries. This tutorial assumes this directory is called
    <span class="code">c:\\libnoise</span>, although you can rename it
    if you want.
2.  You've unzipped the [libnoise
    headers](downloads/libnoiseheaders.zip) (83 KB) into the
    libnoise directory. This will create an <span
    class="code">include\\noise</span> subdirectory within
    that directory.
3.  You've unzipped the [libnoise
    binaries](downloads/libnoisedll.zip) (67 KB) into the
    libnoise directory. This will create a <span class="code">bin</span>
    subdirectory within that directory.
4.  You've added the <span class="code">bin</span> subdirectory to the
    system path. If you do not know how to modify the system path, or
    you have insufficient privileges to do so, copy the <span
    class="code">libnoise.dll</span> file from the <span
    class="code">bin</span> subdirectory into your project directory.

### Configuring Microsoft Developer Studio

To configure Microsoft Developer Studio so that it is aware of the
libnoise directories, perform the following steps:

1.  Run Microsoft Developer Studio, then open the <span
    class="control">Tools | Options</span> menu. The <span
    class="control">Options</span> dialog box appears:

    ![Options dialog](tutorials/images/optionsdlg.png)

2.  Click on the <span class="control">Directories</span> tab:

    ![Options / Directories dialog](tutorials/images/optionsdirdlg.png)

3.  Under the <span class="control">Show directories for:</span>
    drop-down box, select <span class="control">Include files</span>.
    You should notice a dotted box at the bottom of the <span
    class="control">Directories</span> list. Double-click on it and
    enter <span class="code">c:\\libnoise\\include</span>, but replace
    <span class="code">c:\\libnoise</span> with the correct path to the
    libnoise library.

4.  Under the <span class="control">Show directories for:</span>
    drop-down box, select <span class="control">Library files</span>.
    You should notice a dotted box at the bottom of the <span
    class="control">Directories</span> list. Double-click on it and
    enter <span class="code">c:\\libnoise\\bin</span>, but replace <span
    class="code">c:\\libnoise</span> with the correct path to the
    libnoise library.

5.  Click on the <span class="control">OK</span> button. Microsoft
    Developer Studio should now be properly configured.

### Creating a project file

Each time you want to create a project file that uses libnoise, perform
the following steps:

1.  Run Microsoft Developer Studio, then open the <span
    class="control">File | New...</span> menu. The <span
    class="control">New</span> dialog box appears:

    ![New dialog](tutorials/images/newdlg.png)

2.  Make sure the <span class="control">Projects</span> tab is selected.

3.  In the <span class="control">Project name:</span> text box, enter a
    name for this project.

4.  Set the project type to "Console Application" by selecting <span
    class="control">Win32 Console Application</span>. This will allow
    you to concentrate on writing code for these tutorials without
    having to write the (long, ugly) code for a Windows-based GUI.

5.  Click on the <span class="control">OK</span> button. An empty
    project file should now be created.

    **Note for Visual Studio 6 users:** Another dialog box appears that
    prompts the user for the files to create for this project. Select
    <span class="control">Create an empty project</span> and then click
    on the <span class="control">OK</span> button.

6.  Next, you'll need to add the libnoise binaries to your project file.
    Open the <span class="control">Projects | Settings</span> menu. The
    <span class="control">Project Settings</span> dialog box appears:

    ![Project Settings dialog](tutorials/images/projectsettingsdlg.png)

7.  Click on the <span class="control">Link</span> tab:

    ![Project Settings / Link dialog](tutorials/images/projectsettingslinkdlg.png)

8.  In the <span class="control">Settings For:</span> drop-down box
    (top-left corner), select <span class="control">Win32 Debug</span>.

9.  In the <span class="control">Category:</span> drop-down box (first
    control in the right pane), select <span
    class="control">General</span>.

10. Scroll to the very end of the <span class="control">Object/library
    modules:</span> text box. Enter a space character, then enter <span
    class="code">libnoise.lib</span>. Make sure you did not accidentally
    delete all the other modules in that text box.

11. In the <span class="control">Settings For:</span> drop-down box
    (top-left corner), select <span class="control">Win32
    Release</span>.

12. Scroll to the very end of the <span class="control">Object/library
    modules:</span> text box. Enter a space character, then enter <span
    class="code">libnoise.lib</span>. Make sure you did not accidentally
    delete all the other modules in that text box.

13. In the <span class="control">Settings For:</span> drop-down box
    (top-left corner), select <span class="control">Win32
    Debug</span> again. If you do not do this, you cannot use the
    debugger in this project.

14. Click on the <span class="control">OK</span> button. Your project
    file should now be properly configured. You should also save your
    project file at this point.

**Note:** If the path to the ``libnoise.dll`` file is not in the system path, copy the ``libnoise.dll`` file from the ``bin`` subdirectory into your project directory.

You're now ready to start the [second part](tutorial2) of the
tutorial.

## Using libnoise with gcc on UNIX platforms

Before running this tutorial, make sure you've done the following tasks:

1.  You've downloaded the [libnoise headers](downloads/libnoiseheaders.zip) (83 KB) into ``/usr/local/include/noise``.
2.  You've built the binaries from the [libnoise source](downloads/libnoisesrc.zip) (1,628 KB) and copied the resulting binaries into ``/usr/local/lib``.

To compile a source file that uses libnoise, type the following on the
command line:

``g++ *source\_filename* -o *output\_name* -I/usr/local/include -L/usr/local/lib -lnoise``

You're now ready to start the [second part](tutorial2) of the
tutorial.

[Next tutorial &gt;&gt;](tutorial2)

© 2003-2005 Jason Bevins
