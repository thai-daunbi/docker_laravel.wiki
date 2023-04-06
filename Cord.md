### image upload
`if ($request->hasFile('image')) {
$post->image = $request->file('image');
            $imageName = $request->file('image')->getClientOriginalName();
            $request->file('image')->move(public_path('uploads'), $imageName);
            $post->image = 'uploads/' . $imageName;
            $post->save();
 }`
### show image
`<img src="{{ asset('images/' . $post->image) }}" class="mb-2" style="width:400px;height:200px;">`

### npm run
npm run watch는 프로젝트의 파일들을 감시하고 변경이 있을 때마다 자동으로 다시 빌드하는 명령어입니다. 이 명령어를 실행하면 Vue.js 프로젝트의 코드나 스타일 파일 등이 변경될 때마다 브라우저에서 자동으로 새로고침이 되어 반영됩니다.

반면에 npm run dev는 개발용 서버를 실행하는 명령어로, 애플리케이션 개발 과정에서 사용됩니다. 이 명령어를 실행하면 프로젝트를 개발 모드로 실행하여, 변경 사항이 있을 때마다 서버를 다시 시작하여 반영합니다.

즉, npm run watch는 파일을 변경하고 저장할 때마다 자동으로 브라우저를 갱신해주는 빠른 개발 환경을 제공하고, npm run dev는 서버를 실행하고 코드의 변경사항을 실시간으로 반영해 개발자가 애플리케이션을 개발하면서 빠르게 확인할 수 있도록 합니다.