# aknetworks
from kivy.app import App
from kivy.uix.boxlayout import BoxLayout
from kivy.uix.label import Label
from kivy.uix.textinput import TextInput
from kivy.uix.button import Button
import socket, subprocess, platform

class AKLayout(BoxLayout):
    def __init__(self, **kwargs):
        super().__init__(**kwargs)
        self.orientation = "vertical"
        self.padding = 20
        self.spacing = 10
        self.add_widget(Label(text="AK NETWORKS GLOBAL", font_size=26, bold=True, color=(0, 0.6, 0.9, 1)))
        self.add_widget(Label(text="Enterprise Network Diagnostic Tool", font_size=14))
        self.add_widget(Label(text="Enter IP To Test:"))
        self.ip_input = TextInput(hint_text="Example: 8.8.8.8", multiline=False, size_hint_y=None, height=45)
        self.add_widget(self.ip_input)
        self.add_widget(Label(text="Enter Fiber RX Power (dBm):"))
        self.fiber_input = TextInput(hint_text="Example: -12", text="-12", multiline=False, size_hint_y=None, height=45)
        self.add_widget(self.fiber_input)
        self.result = Label(text="Result will appear here...", font_size=14)
        self.add_widget(self.result)
        for title, color, func in [
            ("SWITCH CHECK", (0.1, 0.6, 0.9, 1), self.do_switch),
            ("ROUTER CHECK", (0.1, 0.8, 0.3, 1), self.do_router),
            ("PORTS CHECK", (1, 0.6, 0, 1), self.do_ports),
            ("UPLINK CHECK", (0.5, 0.3, 0.9, 1), self.do_uplink),
            ("FIBER POWER CHECK", (0.9, 0.2, 0.2, 1), self.do_fiber),
            ("FULL DIAGNOSTIC", (0.05, 0.09, 0.16, 1), self.do_full),
        ]:
            btn = Button(text=title, background_color=color, size_hint_y=None, height=50)
            btn.bind(on_press=func)
            self.add_widget(btn)
        self.add_widget(Label(text="AK NETWORKS GLOBAL (c) 2026 | Abdul Kadir", font_size=11))
    def get_ip(self):
        ip = self.ip_input.text.strip()
        if not ip:
            self.result.text = "Please enter an IP address."
            return None
        return ip
    def ping_ok(self, ip):
        param = "-n" if platform.system().lower() == "windows" else "-c"
        try:
            r = subprocess.run(["ping", param, "2", ip], capture_output=True, text=True, timeout=10)
            return "Reply" in r.stdout or "bytes from" in r.stdout
        except:
            return False
    def port_ok(self, ip, port):
        s = socket.socket()
        s.settimeout(4)
        try:
            return s.connect_ex((ip, port)) == 0
        except:
            return False
        finally:
            s.close()
    def do_switch(self, inst):
        ip = self.get_ip()
        if ip: self.result.text = f"SWITCH: {ip} - {'OPERATIONAL' if self.ping_ok(ip) else 'UNREACHABLE'}"
    def do_router(self, inst):
        ip = self.get_ip()
        if ip: self.result.text = f"ROUTER: {ip} - {'OPERATIONAL' if self.ping_ok(ip) else 'UNREACHABLE'} | Internet: {'OK' if self.ping_ok('8.8.8.8') else 'FAILED'}"
    def do_ports(self, inst):
        ip = self.get_ip()
        if not ip: return
        res = []
        for p in [22, 80, 443, 3389]:
            res.append(f"{p}:{'OPEN' if self.port_ok(ip, p) else 'CLOSED'}")
        self.result.text = "PORTS - " + " | ".join(res)
    def do_uplink(self, inst):
        ip = self.get_ip()
        if ip:
            s = self.ping_ok(ip); n = self.ping_ok("8.8.8.8")
            status = "OPERATIONAL" if (s and n) else ("PARTIAL FAILURE" if (s or n) else "FAILURE")
            self.result.text = f"UPLINK: {status}"
    def do_fiber(self, inst):
        try: power = float(self.fiber_input.text.strip() or "-12")
        except: power = -12
        status = "GOOD" if power >= -15 else ("WEAK" if power >= -25 else "CRITICAL")
        self.result.text = f"FIBER: {power} dBm - {status} | Loss: {0-power} dB"
    def do_full(self, inst):
        ip = self.get_ip()
        if ip:
            self.result.text = f"FULL: {ip} - {'OPERATIONAL' if self.ping_ok(ip) else 'UNREACHABLE'} | Port 22: {'OPEN' if self.port_ok(ip,22) else 'CLOSED'}"

class AKApp(App):
    def build(self):
        return AKLayout()

if __name__ == "__main__":
    AKApp().run()
