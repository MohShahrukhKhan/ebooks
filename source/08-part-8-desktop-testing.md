# Part 8: Desktop & Packaging

---

## Chapter 33: PyWebView Desktop Shell

### Learning Objectives
- Wrap the web app in a native window
- Implement system tray
- Ensure single instance

### Why PyWebView?

PyWebView creates a native desktop window that loads the Flask web app. It provides system tray integration and single-instance enforcement — without the complexity of Electron.

```python
# shell/main.py
import threading
import time
import logging
import webview

logger = logging.getLogger(__name__)


def launch_gui(host: str, port: int) -> None:
    """Launch the desktop window pointing to the Flask server."""
    url = f"http://{host}:{port}"

    # Wait for server to be ready
    import requests
    for _ in range(30):
        try:
            resp = requests.get(f"{url}/api/health", timeout=2)
            if resp.status_code == 200:
                break
        except requests.ConnectionError:
            time.sleep(1)

    # Create native window
    webview.create_window(
        title="AutoApply",
        url=url,
        width=1200,
        height=800,
        resizable=True,
        min_size=(800, 600),
    )

    webview.start(
        private_mode=False,
        storage_path=str(Path.home() / ".autoapply" / "webview"),
    )
```

### System Tray

```python
# shell/tray.py
import pystray
from PIL import Image
import threading


def create_tray(show_window_fn, quit_fn):
    """Create a system tray icon with a menu."""
    icon_image = Image.new("RGB", (64, 64), color=(34, 197, 94))

    menu = pystray.Menu(
        pystray.MenuItem("Show Window", show_window_fn),
        pystray.MenuItem("Quit", quit_fn),
    )

    icon = pystray.Icon("autoapply", icon_image, "AutoApply", menu)
    icon.run()
```

### Single Instance

```python
# shell/single_instance.py
import os
import sys
import tempfile
import atexit


class SingleInstance:
    """Ensure only one instance of the app runs at a time."""

    def __init__(self):
        self.lock_file = Path(tempfile.gettempdir()) / "autoapply.lock"
        self.fd = None

    def acquire(self) -> bool:
        try:
            self.fd = os.open(
                str(self.lock_file),
                os.O_CREAT | os.O_EXCL | os.O_RDWR,
            )
            atexit.register(self.release)
            return True
        except FileExistsError:
            return False

    def release(self):
        if self.fd is not None:
            os.close(self.fd)
            self.lock_file.unlink(missing_ok=True)
```

### Integration in run.py

```python
def main() -> None:
    parser = argparse.ArgumentParser()
    parser.add_argument("--gui", action="store_true", help="Launch desktop window")
    args = parser.parse_args()

    if args.gui:
        from shell.single_instance import SingleInstance
        if not SingleInstance().acquire():
            print("AutoApply is already running")
            sys.exit(1)

    port = _find_free_port()
    _setup_data_dirs()
    _configure_logging()

    from app import create_app
    app, sio = create_app()

    if args.gui:
        from shell.main import launch_gui
        threading.Thread(target=launch_gui, args=("127.0.0.1", port), daemon=True).start()

    sio.run(app, host="127.0.0.1", port=port, debug=False, allow_unsafe_werkzeug=True)
```

### Summary

PyWebView wraps the web app in a native desktop window. The system tray provides quick access. Single-instance enforcement prevents duplicate windows.

### Try It

1. Add minimize-to-tray on window close
2. Implement a startup notification (toast) when the server is ready
3. Add custom app icon to the window

---

## Chapter 34: PyInstaller Packaging

### Learning Objectives
- Create a standalone executable
- Bundle Python and dependencies
- Handle cross-platform builds

### PyInstaller Spec

```python
# autoapply.spec
import sys
from pathlib import Path

block_cipher = None

a = Analysis(
    ['run.py'],
    pathex=[],
    binaries=[],
    datas=[
        ('templates', 'templates'),
        ('static', 'static'),
        ('config', 'config'),
        ('db', 'db'),
        ('core', 'core'),
        ('bot', 'bot'),
        ('routes', 'routes'),
        ('shell', 'shell'),
    ],
    hiddenimports=[
        'gevent',
        'engineio.async_drivers.gevent',
        'pydantic',
        'keyring',
        'apscheduler',
    ],
    hookspath=[],
    runtime_hooks=[],
    excludes=[],
    win_no_prefer_redirects=False,
    win_private_assemblies=False,
    cipher=block_cipher,
    noarchive=False,
)

pyz = PYZ(a.pure, a.zipped_data, cipher=block_cipher)

exe = EXE(
    pyz,
    a.scripts,
    a.binaries,
    a.zipfiles,
    a.datas,
    [],
    name='AutoApply',
    debug=False,
    bootloader_ignore_signals=False,
    strip=False,
    upx=True,
    upx_exclude=[],
    runtime_tmpdir=None,
    console=False,
    disable_windowed_traceback=False,
    argv_emulation=False,
    target_arch=None,
    codesign_identity=None,
    entitlements_file=None,
    icon='shell/icons/icon.ico' if sys.platform == 'win32' else None,
)
```

### Build Script

```bash
# Build standalone executable
pip install pyinstaller
pyinstaller autoapply.spec

# Output in dist/AutoApply/
# dist/AutoApply/
# ├── AutoApply.exe (or AutoApply on Mac/Linux)
# ├── templates/
# ├── static/
# └── ... (bundled Python runtime)

# Cross-platform builds
# Windows: Run on Windows
# macOS:   Run on macOS
# Linux:   Run on Linux
```

### Summary

PyInstaller bundles everything into a single executable. Users download one file and run it — no Python, no dependencies to install.

### Try It

1. Build the executable for your platform
2. Add version information to the executable
3. Create a GitHub Actions workflow for automated builds
