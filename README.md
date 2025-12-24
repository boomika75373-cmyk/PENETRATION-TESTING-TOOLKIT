# PENETRATION-TESTING-TOOLKIT

import os
import socket
import requests

# ---------- Ping sweep ----------
def ping_sweep():
    prefix = input("Network prefix (e.g. 192.168.1.): ")
    print(f"[+] Ping sweep on {prefix}1-254")

    for i in range(1, 255):
        ip = f"{prefix}{i}"
        # Linux/macOS command; on Windows change to: ping -n 1 -w 100
        res = os.system(f"ping -c 1 -W 1 {ip} > /dev/null 2>&1")
        if res == 0:
            print(f"[+] Host up: {ip}")

# ---------- Port scanner ----------
def port_scan():
    target = input("Target IP/host: ")
    start = int(input("Start port: "))
    end = int(input("End port: "))

    print(f"[+] Scanning {target} ports {start}-{end}")
    for port in range(start, end + 1):
        s = socket.socket()
        s.settimeout(0.5)
        if s.connect_ex((target, port)) == 0:
            print(f"[OPEN] {target}:{port}")
        s.close()
    print("[+] Port scan done")

# ---------- Directory brute force ----------
def dir_bruteforce():
    base_url = input("Base URL (e.g. http://example.com): ")
    if not base_url.startswith("http"):
        base_url = "http://" + base_url

    wordlist = input("Wordlist file path: ")
    print(f"[+] Dir brute force on {base_url} using {wordlist}")

    try:
        with open(wordlist, "r", encoding="utf-8", errors="ignore") as f:
            for line in f:
                word = line.strip()
                if not word:
                    continue
                url = base_url.rstrip("/") + "/" + word
                try:
                    r = requests.get(url, timeout=2, allow_redirects=False)
                    if r.status_code in (200, 301, 302, 403):
                        print(f"[FOUND] {url} -> {r.status_code}")
                except Exception:
                    pass
    except FileNotFoundError:
        print("[-] Wordlist file not found")

    print("[+] Dir brute force done")

# ---------- Menu ----------
def main():
    while True:
        print("\n--- Simple Pentest Toolkit ---")
        print("1) Ping sweep")
        print("2) Port scan")
        print("3) Dir brute force")
        print("4) Exit")
        choice = input("Choose option: ")

        if choice == "1":
            ping_sweep()
        elif choice == "2":
            port_scan()
        elif choice == "3":
            dir_bruteforce()
        elif choice == "4":
            break
        else:
            print("Invalid choice")

if __name__ == "__main__":
    main()

