# Execution

The script(s) can be executed outside of AsgredLists: you can launch these scripts using PyRAF directly.

If the execution is handled by AsgredLists, the program will take care of all the automatic parts of the reduction, the _stupid_ parts, if you will. Let's explain this considering how the `wlcal` task: the program will check if DS9 is running and launching it if it was closed, check the `rms` of interpolations and accept those interpolations whose `rms` is below the threshold set by the user in the `Advanced Options for PyRAF tasks`, combine monodimensional spectra, and so on.

The program will **not** do _intelligent_ things, as identify lines in the lamps, decide if accept an interpolation with a `rms` higher than the threshold anyway or reject it and re-identify the lines, extract the monodimensional spectrum, and so on.
 
The PyRAF session in the `Execution` tab is not emulated: it is real, it is running and it is actually at your disposal, so you can work with PyRAF within AsgredLists as usual.

## Why PyRAF

You might wonder "Since PyRAF is basically IRAF run through Python, why not using IRAF directly instead?"

It is a valid point and the answer we found is a little disappointing: IRAF run on `xgterm` terminal, and the Linux kernel **forbids** to a whatever program to control a terminal from another terminal or from another program. This is a very important security feature that happens to be very annoying for the purposes of this program.

Digging around, we found a couple of workaround but each of them have serious flows that make them unfit for the task.

### ttyecho

This is maybe the most promising piece of code found googling around:

    #include <stdio.h>
    #include <stdlib.h>
    #include <fcntl.h>
    #include <sys/stat.h>
    #include <sys/ioctl.h>
    #include <string.h>
    #include <unistd.h>
    void print_help(char *prog_name) {
            printf("Usage: %s [-n] DEVNAME COMMAND\n", prog_name);
            printf("Usage: '-n' is an optional argument if you want to push a new line at the end of the text\n");
            printf("Usage: Will require 'sudo' to run if the executable is not setuid root\n");
            exit(1);
    }
    int main (int argc, char *argv[]) {
        char *cmd, *nl = "\n";
        int i, fd;
        int devno, commandno, newline;
        int mem_len;
        devno = 1; commandno = 2; newline = 0;
        if (argc < 3) {
            print_help(argv[0]);
        }
        if (argc > 3 && argv[1][0] == '-' && argv[1][1] == 'n') {
            devno = 2; commandno = 3; newline=1;
        } else if (argc > 3 && argv[1][0] == '-' && argv[1][1] != 'n') {
            printf("Invalid Option\n");
            print_help(argv[0]);
        }
        fd = open(argv[devno],O_RDWR);
        if(fd == -1) {
            perror("open DEVICE");
            exit(1);
        }
        mem_len = 0;
        for ( i = commandno; i < argc; i++ ) {
            mem_len += strlen(argv[i]) + 2;
            if ( i > commandno ) {
                cmd = (char *)realloc((void *)cmd, mem_len);
            } else { //i == commandno
                cmd = (char *)malloc(mem_len);
            }
            strcat(cmd, argv[i]);
            strcat(cmd, " ");
        }
      if (newline == 0)
            usleep(225000);
        for (i = 0; cmd[i]; i++)
            ioctl (fd, TIOCSTI, cmd+i);
        if (newline == 1)
            ioctl (fd, TIOCSTI, nl);
        close(fd);
        free((void *)cmd);
        exit (0);
    }

This simple C program is **actually** capable of sending commands to another terminal. The first problem is that the user **is required** to determine the terminal on which IRAF is running, that could be annoying for the user, but the real deal-breaker is that it is not capable of read what the IRAF terminal is doing: AsgredLists could not control IRAF if IRAF is not telling it what it's doing. Needless to say, we tried for long time to read the IRAF terminal using all the ways we had at our disposal (_e.g._: _file descriptors_, _pty_, ecc.) but we couldn't make it work.

### Pipe files

Another promising approach is to use two files: one file is used to send commands to IRAF; IRAF replies writing the answer on a second file. At this point AsgredLists opens both files and use them to do the work. The first problem is that this link is **unstable**, meaning that one or both the processes that control these files crash after a few interaction. The second problem is that the user could not simply start IRAF: it has to run `xgterm` and launch IRAF in a suitable way to duplicate IRAF output to one file and get the input from the other: again, this is an unacceptable burden on the user. Finally, IRAF output is somehow broken by this approach: let's execute `epar display` for instance, its output being a long list of options. Normally, you need to scroll down to see the options you need: this is somehow impossible now, IRAF cannot scroll any list.

### How it is done

Lost any hope of using IRAF, we found that PyRAF is working as a dream and it interacts perfectly with our program. This is how it is done.

First thing, let's run a terminal within the program using the command:

    script -fqe /dev/null

At this point we have a running terminal that we can control and that works like any other terminal run in Linux. The `/dev/null` represents the output to which write the output of the terminal, in this case nowhere.

Now we browse to the `IRAF home`, _i.e._ the path of the `login.cl` file, and launch PyRAF as usual sending the command:

    pyraf

Now we are up and running, with a valid instance of PyRAF ready to work.