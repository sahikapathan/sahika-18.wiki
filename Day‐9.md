1. go to the github.


2.create new repository "CodeQL".


3.click on create new file.


4.and add file named as ".github/workflows/codeql_analysis.yml and add this code

CODE:


name: "CodeQL"

on:
  push:
    branches: [ "main" ]
  pull_request:
    # The branches below must be a subset of the branches above
    branches: [ "main" ]
  schedule:
    - cron: '0 3 * * 1'  # every Monday at 3 AM

jobs:
  analyze:
    name: Analyze
    runs-on: ubuntu-latest

    permissions:
      actions: read
      contents: read
      security-events: write

    strategy:
      fail-fast: false
      matrix:
        language: [ 'python' ]

    steps:
    - name: Checkout repository
      uses: actions/checkout@v4

    - name: Initialize CodeQL
      uses: github/codeql-action/init@v3
      with:
        languages: ${{ matrix.language }}

    - name: Autobuild
      uses: github/codeql-action/autobuild@v3

    - name: Perform CodeQL Analysis
      uses: github/codeql-action/analyze@v3



5.add new file "crypto_script.py" and add code


CODE:


from cryptography.fernet import Fernet

# Generate and save a key
def generate_key():
    key = Fernet.generate_key()
    with open("secret.key", "wb") as key_file:
        key_file.write(key)

# Load the previously generated key
def load_key():
    return open("secret.key", "rb").read()

# Encrypt a message
def encrypt_message(message: str, key: bytes) -> bytes:
    f = Fernet(key)
    encrypted = f.encrypt(message.encode())
    return encrypted

# Decrypt a message
def decrypt_message(encrypted_message: bytes, key: bytes) -> str:
    f = Fernet(key)
    decrypted = f.decrypt(encrypted_message)
    return decrypted.decode()

if __name__ == "__main__":
    generate_key()
    key = load_key()

    original_message = "TopSecret123"
    encrypted = encrypt_message(original_message, key)
    print(f"Encrypted: {encrypted}")

    decrypted = decrypt_message(encrypted, key)
    print(f"Decrypted: {decrypted}")

6.go to the settings and click Advanced security.




7.we find optins like codeQL analysis,we find "setup" click on this and select "Advanced".


8.next there are two options in protection rules,security alert and severity level ,click on this and there are many options select "Any", and another option is standard alert severity level,click on this and there are many options and select "Any".


9.go to the code and add file "flawed.py" and add code

CODE:

from Crypto.Cipher import AES
import hashlib

# 🚫 Hardcoded secret key
SECRET_KEY = 'my_weak_secret'  # CodeQL will detect this as hardcoded secret

# 🚫 Weak hash function (MD5)
def get_md5_hash(data):
    return hashlib.md5(data.encode()).hexdigest()

# 🚫 Using ECB mode (Electronic Codebook)
def encrypt_message(message):
    key = SECRET_KEY.ljust(16)[:16].encode()  # force to 16 bytes
    cipher = AES.new(key, AES.MODE_ECB)
    padded_message = message + ' ' * (16 - len(message) % 16)  # naive padding
    encrypted = cipher.encrypt(padded_message.encode())
    return encrypted

def decrypt_message(encrypted):
    key = SECRET_KEY.ljust(16)[:16].encode()
    cipher = AES.new(key, AES.MODE_ECB)
    decrypted = cipher.decrypt(encrypted).decode().strip()
    return decrypted

if __name__ == "__main__":
    message = "SensitiveData123"
    
    # Hashing (bad practice: MD5)
    print("MD5 Hash:", get_md5_hash(message))

    # Encryption (bad practice: ECB mode, hardcoded key)
    encrypted = encrypt_message(message)
    print("Encrypted:", encrypted)

    decrypted = decrypt_message(encrypted)
    print("Decrypted:", decrypted)

10.go to the security, we find a security option ,click on this we fing s code scanning1 ,click on this .



11. we find 1 open / 1 close option, and two option,click 1st option and  click "Dismiss alert" .