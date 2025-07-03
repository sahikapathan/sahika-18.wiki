1) docker container run -d --name nginx-1 -p 80:80 nginx
2) docker container ls
3) docker swarm init --advertise-addr=192.168.0.23

docker swarm join --token
SWMTKN-1-621hdy7u66x81s8nnvq45ce7hv665sdntry5mhv6apsw7tb2tt-626ezmw641ig04hr67cgoqjk0 192.168.0.13:2377

ssh-keygen

4) Copy the Swan command prompted!****
5) Copy paste the swan command new instances
6) docker node ls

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

**HTML CODE**:
 <!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8">
    <title>Welcome</title>
  </head>
  <body>
    <h1>Welcome</h1>
  </body>
</html>