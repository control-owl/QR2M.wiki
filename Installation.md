# How to install QR2M

To set up **QR2M** on your system, follow these steps:

## Prerequisites

Ensure you have the following installed:

1. **Rust**
2. **GTK4, libadwaita, and pkg-config**

### 1. Rust

#### macOS, Linux, or another Unix-like OS

```bash
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
```
Rust official documentation: [Rust-Lang.org](https://www.rust-lang.org/tools/install)

#### Windows

Please follow official Rust instructions: [Other-Installation-Methods](https://forge.rust-lang.org/infra/other-installation-methods.html)

### 2. GTK4, libadwaita, and pkg-config

#### On Debian-based systems (Ubuntu, Linux Mint, etc.)
```bash
sudo apt install libgtk-4-dev libadwaita-1-dev pkg-config
```

#### On RPM-based systems (Fedora, Red Hat, CentOS, etc.)
```bash
sudo dnf install gtk4-devel libadwaita-devel pkgconf-pkg-config
```

#### Or for older systems using yum:
```bash
sudo yum install gtk4-devel libadwaita-devel pkgconf-pkg-config
```

#### On Arch-based systems (Arch Linux, Manjaro, etc.)
```bash
sudo pacman -S gtk4 libadwaita pkgconf
```

#### On openSUSE
```bash
sudo zypper install gtk4-devel libadwaita-devel pkgconf
```

#### On macOS
```bash
brew install gtk4 libadwaita pkg-config
```

#### On Windows
Refer to the [GTK Windows Installation Guide](https://www.gtk.org/docs/installations/windows) for setting up GTK4. libadwaita and pkg-config may require additional manual setup.

---

## Install QR2M

Now that you have Rust, GTK4, libadwaita, and pkg-config installed, you can proceed to install QR2M:

### Clone the Repository

```bash
git clone https://github.com/control-owl/QR2M.git
cd QR2M
```

### Build the Project

#### Build Offline version

- Disable ANU, QRNG and internet access

```bash
cargo build --release
```

#### Build Full version

- Enable ANU and QRNG

```bash
cargo build --release --features full
```

#### Build Development version

- This is only for testing and developing
- Not recommended to use

```bash
cargo build --release --features dev
```

### Run the Application

#### Offline

```bash
cargo run --release
```

#### Full

```bash
cargo run --release --feature full
```

#### Dev

```bash
cargo run --release --feature dev
```
