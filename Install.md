How I would in install

Can use venv
```bash
python3 -m venv .

# Windows git bash
source Scripts/activate
```

torch with cuda can be installed using
```bash
pip3 install torch torchvision torchaudio --index-url https://download.pytorch.org/whl/cu118
```

Then
```bash
pip3 install -r requirements.txt
```