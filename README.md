# [nccgroup/singularity](https://github.com/nccgroup/singularity) quick-setup script

This script automates the setup process for Singularity of Origin DNS rebinding framework. It installs dependencies, compiles the server, configures DNS settings, and optionally creates a systemd service.

## Usage

```bash
python3 quick-setup.py <domain> [--ports PORT ...] [--service] [--force]
```

**Examples:**
- `python3 quick-setup.py yourdomain.com` - Basic setup
- `python3 quick-setup.py yourdomain.com --service` - Create systemd service
- `python3 quick-setup.py yourdomain.com --ports 3000 9000` - Add extra ports
- `python3 quick-setup.py yourdomain.com --service --ports 3000` - Service with extra ports

The script automatically exposes Singularity on ports 80 and 8080, plus any additional ports you specify.

