# Development of MIDI2LR
Welcome to the MIDI2LR wiki!
please refer [original wiki](https://github.com/rsjaffe/MIDI2LR/wiki/) for generic MIDI2LR usage.
This wiki describes development part of MIDI2LR.
Sorry for this wiki is partly(mainly?) described in Japanese.
## Structure of MIDI2LR 
MIDI2LRは２つのパートから出来ている。
* Application
MIDI機器からMIDIメッセージを受け取り中間コマンドにしてローカルソケット経由でLua plugin に渡す。
MIDIメッセージと中間コマンドの対応はUIで設定する
* Lua plugin
ローカルソケットで中間コマンドを待機する。受信したらコマンドを解析してLightroom Classic APIを使用して現像処理を行う。
## 中間コマンド
コマンドの内容は[original wiki](https://github.com/rsjaffe/MIDI2LR/wiki/)を参照
中間コマンドの形式はAscii文字列