# Linux-IPC-Shared-memory
Ex06-Linux IPC-Shared-memory

# AIM:
To Write a C program that illustrates two processes communicating using shared memory.

# DESIGN STEPS:

### Step 1:

Navigate to any Linux environment installed on the system or installed inside a virtual environment like virtual box/vmware or online linux JSLinux (https://bellard.org/jslinux/vm.html?url=alpine-x86.cfg&mem=192) or docker.

### Step 2:

Write the C Program using Linux Process API - Shared Memory

### Step 3:

Execute the C Program for the desired output. 

# PROGRAM:

## Write a C program that illustrates two processes communicating using shared memory.
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <unistd.h>
#include <sys/shm.h>
#include <sys/types.h>
#include <sys/wait.h>

#define TEXT_SZ 2048

struct shared_use_st {
    int written;
    char some_text[TEXT_SZ];
};

int main()
{
    int shmid;
    void *shared_memory;
    struct shared_use_st *shared_stuff;
    pid_t pid;

    // Create shared memory
    shmid = shmget(IPC_PRIVATE,
                   sizeof(struct shared_use_st),
                   0666 | IPC_CREAT);

    if (shmid == -1) {
        perror("shmget failed");
        exit(EXIT_FAILURE);
    }

    printf("Shared memory id = %d\n", shmid);

    // Attach shared memory
    shared_memory = shmat(shmid, NULL, 0);

    if (shared_memory == (void *)-1) {
        perror("shmat failed");
        exit(EXIT_FAILURE);
    }

    shared_stuff = (struct shared_use_st *)shared_memory;

    // Initialize
    shared_stuff->written = 0;

    // Create child process
    pid = fork();

    if (pid < 0) {
        perror("fork failed");
        exit(EXIT_FAILURE);
    }

    if (pid == 0) {
        // Child process - Consumer
        printf("Child process waiting for message...\n");

        while (shared_stuff->written == 0) {
            sleep(1);
        }

        printf("Child received: %s\n",
               shared_stuff->some_text);

        // Detach shared memory
        shmdt(shared_memory);

        exit(EXIT_SUCCESS);
    }
    else {
        // Parent process - Producer
        printf("Parent process writing message...\n");

        strcpy(shared_stuff->some_text,
               "Hello from parent process!");

        shared_stuff->written = 1;

        // Wait for child
        wait(NULL);

        // Detach shared memory
        shmdt(shared_memory);

        // Remove shared memory
        shmctl(shmid, IPC_RMID, NULL);

        printf("Shared memory removed.\n");
    }

    return 0;
}




## OUTPUT
<img width="541" height="278" alt="image" src="https://github.com/user-attachments/assets/5eed7fcf-c6e5-4a5b-8183-ebf52741b58e" />


# RESULT:
The program is executed successfully.
