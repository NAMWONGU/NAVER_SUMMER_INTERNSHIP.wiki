# formater
```
google에서 제공하는 표준 안드로이드 style 적용 후, 일부 수정.
Tab size: 4
Indent: 4
Continuation indent: 8
```
# Code Convention

## 1. Naming
### 1.1.1 class
1. 첫 문자는 무조건 대문자로 한다.
2. Android 기능을 제일 끝에 표시한다.

```
<example>
SignInActivity, SignInFragment, ImageUploaderService, ChangePasswordDialog.
```
### 1.1.2 Fields 
1. 코드의 제일 상단에 기록한다.
2. private의 경우 m으로 시작한다.
3. private static의 경우 s로 시작한다.
4. public의 경우 public으로 시작한다.
5. public static의 경우 무조건 대문자로 적어준다.
6. variable의 type(기능)은 가장 마지막에 적어준다. (primitive type은 생략해도 된다.)
7. http.response package의 Response들과 otto.event package의 Event들은 해당 규칙을 무시한다.
```
<example>
private static MyClass sInstance
public ImageView publicYesBtnImageView
private ImageView mYesBtnImageView
private int mTmpInt
private String mNickname
```
### 1.2. Resources files
### 1.2.1 Drawable files
| Asset Type   | Prefix            |		Example               |
|--------------| ------------------|-----------------------------|
| Action bar   | `ab_`             | `ab_stacked.9.png`          |
| Button       | `btn_`	            | `btn_send_pressed.9.png`    |
| Dialog       | `dialog_`         | `dialog_top.9.png`          |
| Divider      | `divider_`        | `divider_horizontal.9.png`  |
| Icon         | `ic_`	            | `ic_star.png`               |
| Menu         | `menu_	`           | `menu_submenu_bg.9.png`     |
| Notification | `notification_`	| `notification_bg.9.png`     |
| Tabs         | `tab_`            | `tab_pressed.9.png`         |
### 1.2.2 Drawable Icon
| Asset Type                      | Prefix             | Example                      |
| --------------------------------| ----------------   | ---------------------------- |
| Icons                           | `ic_`              | `ic_star.png`                |
| Launcher icons                  | `ic_launcher`      | `ic_launcher_calendar.png`   |
| Menu icons and Action Bar icons | `ic_menu`          | `ic_menu_archive.png`        |
| Status bar icons                | `ic_stat_notify`   | `ic_stat_notify_msg.png`     |
| Tab icons                       | `ic_tab`           | `ic_tab_recent.png`          |
| Dialog icons                    | `ic_dialog`        | `ic_dialog_info.png`         | 
### 1.2.3 Layout Files
| Component        | Class Name             | Layout Name                   |
| ---------------- | ---------------------- | ----------------------------- |
| Activity         | `UserProfileActivity`  | `<package>_<필요하다면>_activity.xml`   |
| Fragment         | `SignUpFragment`       | `<package>_<필요하다면>_fragment.xml`        |
| Dialog           | `ChangePasswordDialog` | `<package>_dialog.xml`  |
| AdapterView item | ---                    | `<package>_item.xml`             |
| Partial layout   | ---                    | `<package>_bar.xml`       |
### 1.3. String constants
| Element            | Field Name Prefix |
| -----------------  | ----------------- |
| SharedPreferences  | `PREF_`             |
| Bundle             | `BUNDLE_`           |
| Fragment Arguments | `ARGUMENT_`         |
| Intent Extra       | `EXTRA_`            |
| Intent Action      | `ACTION_`           |
```
<example>
static final String PREF_EMAIL = "PREF_EMAIL";
static final String BUNDLE_AGE = "BUNDLE_AGE";
static final String ARGUMENT_USER_ID = "ARGUMENT_USER_ID";

static final String EXTRA_SURNAME = "com.myapp.extras.EXTRA_SURNAME";
static final String ACTION_OPEN_USER = "com.myapp.action.ACTION_OPEN_USER";
```
## 2. Class member ordering
1. Constants
2. Fields
3. Constructors
4. Override methods and callbacks (public or private)
5. Public methods
6. Private methods
7. Inner classes or interfaces

## 3. Coding pattern
### 3.1 Intent 
무조건 사용하는 곳에서 생성을 해준다.
```
//해당 Activity를 사용하는 곳에서 static으로 intent를 생성해서 return
public static Intent getStartIntent(Context context, User user) {
	Intent intent = new Intent(context, ThisActivity.class);
	intent.putParcelableExtra(EXTRA_USER, user);
	return intent;
}
```
### 3.2 Http 통신
1. http.response package에 전달받을 Response 클래스 추가.
2. http package의 HttpRequests 클래스에 Request를 생성하는 Method 추가. Method name은 해당 Request의 Url명을 따름.
3. 통신을 사용하는 클래스에 http[Method][Request Url]으로 해당 리퀘스트를 사용하는 method 추가.
```
<example>
//Response 클래스 추가
package <packagename>.util.http.responses;
public class SessionLogin extends DefaultResponse {

    public String app_code;
    public String app_url;
    public String app_current_version;
    public String app_min_version;
    public boolean upgrade_flag;
    public String online_ssid;
    public int user_code;
}
//Request 추가
package <packagename>.util.http;
public class HttpRequests {

    public static HttpObjectRequest<SessionLogin> sessionLogin(Context context,
                                                               HttpResponse.SuccessListener<SessionLogin> successListener) {
        String url = BasicInfo.SERVER_URL + "session_login";
        Bundle bundle = getCurrentSessionBundle();
        bundle.putString("app_code", BasicInfo.APP_CODE);
        bundle.putString("app_version", BasicInfo.APP_VERSION);
        bundle.putString("language_code", BasicInfo.LANGUAGE_CODE);
        bundle.putString("push_key", PropertyManager.getInstance().getPropertyPushKey());

        HttpObjectRequest<SessionLogin> request = makeStringPostRequest(context, url, SessionLogin.class, successListener, bundle);
        request.setProgressVisivility(true);
        requestPerform(request);
        return request;
    }

    ...

}
//통신을 사용하길 원하는 곳에 해당 method 추가.
private void intro1httpPostSessionLogin() {

        HttpRequests.sessionLogin(StartingActivity.this, new HttpResponse
                .SuccessListener<SessionLogin>() {
            @Override
            public void onSuccessResponse(SessionLogin response) {
                PropertyManager.getInstance().setPropertyOnlineSsid(response.online_ssid);
                intro_2_AppVersion_Check(response.app_min_version, response.app_current_version, response.app_url);
            }
        });
    }

```
### 3.3 Dialog
1. Dialog를 사용하려는 Activity에 DialogListener implement하기.
2. 버튼이 하나인 경우 confirm, 버튼이 2개인 경우 alert로 DialogFragment클래스에서 다이얼로그 생성하고 Tag를 붙이기.
3. override된 DialogListener에서 Tag에 따라서 각각의 클릭 Listener만들기.
```
public class MakePaperActivity extends Activity implements CustomDialogFragment.CustomDialogListener {

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        ...
        CustomDialogFragment.confirm(getFragmentManager(), "쪽지 전송", "연락처를 입력하세요.");//버튼 한개
        CustomDialogFragment.confirm(getFragmentManager(), "개인쪽지", "사용자에게 쪽지를 추가로 전달합니다.", "FINISH");
        CustomDialogFragment.alert(getFragmentManager(), "쪽지전송", "쪽지를 보내시겠습니까?", "SEND");//버튼 2개
        ...
    }

    @Override
    public void onPositiveClick(DialogFragment dialog) {
        String tag = ((CustomDialogFragment) dialog).getIdentifier();

        if (tag != null) {
            switch (tag) {
                case "SEND":
                    paperSend();
                    break;
                case "FINISH":
                    sendBroadcast(new Intent("PostboxInit"));
                    sendBroadcast(new Intent("PostBoxFragment"));
                    finish();
                    ActivityAnimator anim = new ActivityAnimator();
                    anim.fadeAnimation(MakePaperActivity.this);
                    break;
            }
        }
    }

}
```
### 3.4 otto
1. otto.event package에 CallBack할 Event class 추가.
2. CallBack이 호출되는 class에서 @Subscribe을 method에 달고 CallBack method 추가. method명은 on<Event명>
3. CallBack을 호출하는 class에서 post
```
//이벤트 클래스 정의
package <packagename>.otto.event;
public class NicknameChangedEvent {
    public final String nickname;
    public final int paperCount;

    public NicknameChangedEvent(String nickname, int paperCount) {
        this.nickname = nickname;
        this.paperCount = paperCount;
    }
}

//실제 사용할 클래스에서의 CallBack method 추가
@Subscribe
    public void onNicknameChanged(NicknameChangedEvent event) {
        mNicknameTextView.setText(event.nickname);
        mPaperCountTextView.setText(event.paperCount + "개");
    }

//이후 해당 Callback을 호출할 곳에서 사용.
BusProvider.getInstance().post(new NicknameChangedEvent(result.nickname, result.paper_count));
```