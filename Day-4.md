**GIT**:
  Git is a distributed version control system used to track changes in source code during software development. It allows multiple developers to work on project simultaneously, manage code history,collaborate efficiently.

**GIT HUB**:
  GitHub is a cloud-based platform that hosts Git repositories and provides tools for collaboration,version control,and project management.It supports features like pull requests,issues,and GitHub actions for CI/CD.

**DOCKER**:
  Docker is a platform that enables developers to package applications into containers-lightweight,portable,and self-sufficient units that include everything needed to run the applications (code, runtime, libraries, etc..).

**VIRTUALIZATION**:
 Virtualization is the process of creating virtual instances of computing resources, such as operating system,servers,or storage, on a single physical hardware system using a hypervisor.

**CONTAINER**:
  A container is a lightweight, portable, and isolated environment that runs a piece of software and all its dependencies. Unlike virtual machines, containers share the host OS kernel, making then faster and more resources efficient.

**HYPERVISOR**
  A hypervisor (also called a Virtual Machine Monitor or VMM) is a software layer that enables the creation and management of Virtual Machines (VMs) by allocating physical resources to each VM.

**SPLINTER CODE**
name: Super-Linter

on: push

permissions: # Explicit permissions (recommended by Checkov)
  contents: read

jobs:
  super-lint:
    name: Lint code base
    runs-on: ubuntu-latest

    steps:
      - name: Checkout code
        uses: actions/checkout@v2

      - name: Run Super-Linter
        uses: github/super-linter@v6
        env:
          DEFAULT_BRANCH: main
          GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}

**OR**
 name: Super-Linter

on: push

permissions:
  contents: read

jobs:
  super-lint:
    name: Lint code base
    runs-on: ubuntu-latest

    steps:
      - name: Checkout code
        uses: actions/checkout@v4

      - name: Run Super-Linter
        uses: github/super-linter@v6
        env:
          DEFAULT_BRANCH: main
          GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
          VALIDATE_ALL_CODEBASE: true

**HTML CODE**
: <!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8">
    <title>Welcome</title>
  </head>
  <body>
    <h1>Welcome</h1>
  </body>
</html>

**VS CODE:**
1)first create a folder name "micro services".
2)In VS code, click on a file.
3)click on "open folder". 
4)then select the folder "micro services".
5)Click the extension
6)and search there "go".
7)then we file the option go ,click on this.
8)install the go in chrome "go download".
9)login in go.
10) create a file name "main.go".
11) in main.go file write the code,
CODE:
import (### 
	"fmt"
	"log"
	"net/http"
)
func main() {
	http.HandleFunc("/", func(w http.ResponseWriter, r *http.Request) {
		switch r.URL.Path {
		case "/hello":
			fmt.Fprintf(w, "Hello, World!")
		case "/name":
			fmt.Fprintf(w, "Sahika pathan")
		case "/RegNumber":
			fmt.Fprintf(w, "18")
		case "/Department":
			fmt.Fprintf(w, "BCA")
		case "/Color":
			fmt.Fprintf(w, "Black")
		default:
			http.NotFound(w, r)
		}
	})

	fmt.Printf("Server running (port=8080), route: http://localhost:8080/hello\n")
	if err := http.ListenAndServe(":8080", nil); err != nil {
		log.Fatal(err)
	}}




 Step1- cd/var/www/html
 Step2- Add an index.html file in this directory
 Step3- systemctl start apache2
 Step4- ifconfig
 Step5- systemd/system/apache2.service;en> Active
 Step6- systemctl stop apache2
Step7- service apache2 start
Step8-  service apache2 status
Step9- service apache2 stop



/ - The top-level directory is the root file system and contains all the files required to boot the  operating system before other file systems are mounted, as well as the file required to boot other file systems. After boot, all of the other file system are mounted are standard mount points as sub directories of the root.

/bin- contains essential commands.
/boot- consists of the static boot loader, kernel executable, and files required to boot the Linux OS.
/dev  -  contains device files to facilitate access to every hardware device attached to the system. 
/etc-  local system configuration files. configuration files for installed applications may be saved here as well.
/home-  Each user on the system has a sub directory here for the storage.
/lib-  Shared library files that are required for system boot.
/mnt-  Temporary mount point for regular file system.
/opt-   optional files such as third-party tools can be saved here.
/root-  The home directory for the root user.
/sbin- The directory contains executable used for system administration(binary system files).
/tmp-  The operating system and many programs use this directory to store temporary files. This directory is generally cleared upon system boot and may be deleted at other times without any warning.













