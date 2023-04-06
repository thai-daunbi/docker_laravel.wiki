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