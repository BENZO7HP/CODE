cd HARRYv6

# 1. Rename the directory
cd ..
mv HARRYv6 benzo
cd benzo

# 2. Rename the .so files (these are the compiled binaries)
cp data/HARRY32.cpython-312.so data/benzo32.cpython-312.so
cp data/HARRY64.cpython-312.so data/benzo64.cpython-312.so

# 3. Modify run.py to import the new names
cat > run.py << 'EOF'
import platform
import os

os.system('git pull --quiet')

def main():
    architecture = platform.architecture()
    if architecture[0] == '32bit':
        print(' \033[38;5;196m->\033[37m 32BIT DETECTED')
        print(' \033[38;5;196m->\033[37m STARTING BENZO')
        import data.benzo32
    elif architecture[0] == '64bit':
        print(' \033[38;5;196m->\033[37m 64BIT DETECTED')
        print(' \033[38;5;196m->\033[37m STARTING BENZO')
        import data.benzo64
    else:
        exit("\033[38;5;196m->\033[37m UNKNOWN DEVICE TYPE")

if __name__ == "__main__":
    main()
EOF

# 4. Update the requirements.txt (optional branding)
echo -e "requests\nbs4\nfbtoolsbox\nmechanize" > requirements.txt

# 5. Create a README.md for the new name
cat > README.md << 'EOF'
# BENZO

Benzo - Facebook Old/New/Mix ID Cracker Tool
EOF

# 6. Remove the old .so files (optional - keeps things clean)
rm data/HARRY32.cpython-312.so data/HARRY64.cpython-312.so

echo "[+] Rebranded to BENZO successfully!"
