# [Xamarin][iOS]カメラ起動時のパーミッション

```cs
public partial class MyViewController : UIViewController
{
    // ...

    public override void ViewDidLoad()
    {
        // ...

        Button.TouchUpInside += delegate
        {
            var cameraStatus = AVCaptureDevice.GetAuthorizationStatus(AVMediaType.Video);
            if (cameraStatus == AVAuthorizationStatus.Denied || cameraStatus == AVAuthorizationStatus.Restricted)
            {
                DisplayCameraPrefAlert();
                return;
            }
            StartCamera();
        };
    }

    protected void DisplayCameraPrefAlert()
    {
        var alert = UIAlertController.Create("写真の設定が許可されていません。", "撮影した写真を保存するには写真の使用を許可して下さい。", UIAlertControllerStyle.Alert);
        alert.AddAction(UIAlertAction.Create("設定画面を開く", UIAlertActionStyle.Default, action => OpenPref()));
        PresentViewController(alert, animated: true, completionHandler: null);
    }

    protected void OpenPref()
    {
        var url = new NSUrl("App-prefs:root=com.example.myapplication");
        UIApplication.SharedApplication.OpenUrl(url, new Dictionary(), null);
    }

    public void StartCamera()
    {
        var nextView = Storyboard.InstantiateViewController("MyCameraViewController");
        NavigationController.PushViewController(nextView, true);
    }
}
```

ボタンのタッチ時のイベントはdelegateにしてもいいしメソッド作ってもいいっぽい。