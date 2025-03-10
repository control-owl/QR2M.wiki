# How to install QR2M

To set up **QR2M** on your system, follow these steps:

## Prerequisites

Ensure you have the following installed:

1. **Rust** (latest stable version)
2. **GTK4** development libraries


### 1. Rust

#### macOS, Linux, or another Unix-like OS

```bash
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
```
Rust official documentation: [Rust-Lang.org](https://www.rust-lang.org/tools/install)


#### Windows

Please follow official Rust instructions: [Other-Installation-Methods](https://forge.rust-lang.org/infra/other-installation-methods.html)

### 2. GTK4

#### On Debian-based systems (Ubuntu, Linux Mint, etc.)
```bash
sudo apt install libgtk-4-dev
```

#### On RPM-based systems (Fedora, Red Hat, CentOS, etc.)
```bash
sudo dnf install gtk4-devel
```

#### Or for older systems using yum:
```bash
sudo yum install gtk4-devel
```

#### On Arch-based systems (Arch Linux, Manjaro, etc.)
```bash
sudo pacman -S gtk4
```

#### On openSUSE
```bash
sudo zypper install gtk4-devel
```

#### On macOS
```bash
brew install gtk4
```

#### On Windows
Refer to the [GTK Windows Installation Guide](https://www.gtk.org/docs/installations/windows) for setting up GTK4.

---

## Install QR2M

Now, you have rust and gtk4 installed and you can proceed to install QR2M:

### Clone the Repository

```bash
git clone https://github.com/control-owl/QR2M.git
cd QR2M
```

### Build the Project

```bash
cargo build --release
```

### Run the Application

```bash
cargo run --release
```
