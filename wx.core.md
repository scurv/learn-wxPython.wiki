Widgets as sifted by

````
import wx as wx

for i in vars(wx):
    x = vars(wx)[i]
    if "GetDPI" in dir(x):
        print(x.__name__)
````

1. ActivityIndicator
1. AnyButton
1. BitmapButton
1. BitmapToggleButton
1. BookCtrlBase
1. Button
1. CheckBox
1. CheckListBox
1. Choice
1. Choicebook
1. CollapsibleHeaderCtrl
1. CollapsiblePane
1. ColourDialog
1. ColourPickerCtrl
1. ComboBox
1. ComboCtrl
1. ContextHelpButton
1. Control
1. Control
1. ControlWithItems
1. Dialog
1. DirDialog
1. DirFilterListCtrl
1. DirPickerCtrl
1. FileCtrl
1. FileDialog
1. FilePickerCtrl
1. FindReplaceDialog
1. FontDialog
1. FontPickerCtrl
1. Frame
1. Gauge
1. GenericDirCtrl
1. GenericMessageDialog
1. GenericProgressDialog
1. GenericStaticBitmap
1. GraphicsContext
1. HScrolledWindow
1. HVScrolledWindow
1. HeaderCtrl
1. HeaderCtrlSimple
1. InfoBar
1. ListBox
1. ListCtrl
1. ListView
1. Listbook
1. MDIChildFrame
1. MDIChildFrameBase
1. MDIClientWindow
1. MDIParentFrame
1. MenuBar
1. MessageDialog
1. MiniFrame
1. MultiChoiceDialog
1. NonOwnedWindow
1. Notebook
1. Notebook
1. NumberEntryDialog
1. Panel
1. Panel
1. PasswordEntryDialog
1. PickerBase
1. PopupTransientWindow
1. PopupWindow
1. PreviewCanvas
1. PreviewControlBar
1. PreviewControlBar
1. PreviewFrame
1. PreviewFrame
1. PrintAbortDialog
1. ProgressDialog
1. RadioBox
1. RadioButton
1. RearrangeCtrl
1. RearrangeDialog
1. RearrangeList
1. RichMessageDialog
1. ScrollBar
1. ScrolledCanvas
1. ScrolledWindow
1. ScrolledWindow
1. SearchCtrl
1. Simplebook
1. SingleChoiceDialog
1. Slider
1. SpinButton
1. SpinCtrl
1. SpinCtrlDouble
1. SplitterWindow
1. StaticBitmap
1. StaticBox
1. StaticLine
1. StaticText
1. StatusBar
1. TDIChildFrame
1. TextCtrl
1. TextEntryDialog
1. TipWindow
1. ToggleButton
1. ToolBar
1. Toolbook
1. TopLevelWindow
1. TreeCtrl
1. Treebook
1. VListBox
1. VScrolledWindow
1. Window
