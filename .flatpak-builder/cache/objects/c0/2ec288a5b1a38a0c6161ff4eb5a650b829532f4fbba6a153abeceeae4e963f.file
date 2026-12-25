# royal_checkers.py - Native GTK3 + WebKit2 wrapper for Royal Heirloom Checkers
import os
import gi

gi.require_version("Gtk", "3.0")
gi.require_version("WebKit2", "4.1")
from gi.repository import Gtk, WebKit2


def main():
    app_dir = os.path.dirname(os.path.abspath(__file__))
    html_path = os.path.join(app_dir, "index.html")

    window = Gtk.Window(title="Royal Heirloom Checkers")
    window.set_default_size(760, 820)
    window.set_position(Gtk.WindowPosition.CENTER)
    window.connect("destroy", Gtk.main_quit)

    webview = WebKit2.WebView()
    settings = webview.get_settings()
    settings.set_enable_javascript(True)
    settings.set_enable_webaudio(True)
    settings.set_media_playback_requires_user_gesture(False)

    webview.load_uri(f"file://{html_path}")
    window.add(webview)
    window.show_all()
    Gtk.main()


if __name__ == "__main__":
    main()
