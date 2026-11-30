# End-User Streamlit UI Requirements

## 1. Separate User UI

- Create a separate Streamlit UI for end users in another department, while retaining the existing developer UI.
- Keep both UIs in the same `main` branch, with a separate entry point for the user UI, such as `app_user.py`.
- Both UIs should use the same underlying backend programs.
- The user application will run on our internal server and be accessed through a browser using the Streamlit URL and port.
- Use a dedicated API key for the user application, stored in the environment configuration file.
- All user-facing UI text should be in Japanese wherever possible.

## 2. Username and Processing History

- Require users to enter a username before they can use the application.
- The username should contain 3–8 English letters or numbers.
- Explain that the username is used only to distinguish processing results and manage processing history.
  - 「ユーザー名は、処理結果の識別および履歴管理のために使用します。半角英数字3～8文字で入力してください。」
- Create a dedicated history directory for each username and store the user's processing results under that directory to avoid file conflicts between users.
- For Step 2, restrict the historical folder selection dropdown to the current username's directory.
- Display only relative paths below the username directory, rather than full server paths.

## 3. Image Upload and Processing Modes

- In the upload section, clearly inform users that the target sign must be enclosed in a red box in the uploaded photograph.
  - 「作成対象の標識を赤枠で囲んだ画像をアップロードしてください。」
- Remove QA and Refine options from the user UI.
- Retain the following three processing modes:
  - **一括実行（Step 1＋Step 2）**: Image generation followed by SVG generation.
  - **画像生成のみ（Step 1）**: Explain that this mode is intended to evaluate the quality of images generated from uploaded photographs.
  - **SVG生成のみ（Step 2）**: Allow users to select a previously generated image folder from their own processing history and continue from Step 2.

## 4. Processing Status and Buttons

- Clearly display which processing stage is currently running, with Japanese status messages throughout the workflow.
- Disable all start buttons while processing is in progress until the entire requested operation is complete. Keep the Stop button available.
- Remove developer-oriented warnings and informational messages, including job storage paths and API key loading messages. Continue displaying actual errors.

## 5. SVG Fine Adjustment

### Element selection

- Replace internal Python variable names in the element selection interface with user-friendly Japanese labels.
- For icons, use a label such as 「ピクト」.
- For text elements, display the actual text content of each element.
- Use understandable labels for directional branch arrows and other selectable elements.

### Branch arrow punch-out

- Perform the initial branch arrow punch-out when the first SVG version is generated, rather than waiting until manual adjustment is complete.
- When a user selects a branch arrow during fine adjustment, display its current colored, punched-out appearance so that the user can inspect it.
- Export the final version of the branch arrows only after the user confirms the adjustments and proceeds with the final export.

### Position adjustment

- Replace numerical position inputs with up, down, left, and right arrow buttons.
- Provide single-arrow buttons for small movements and double-arrow buttons for slightly larger movements.
- Both movement increments should be relatively small, as this functionality is intended for fine adjustment.
- Users should not need to understand the coordinate system or coordinate origin.

### Reference photograph

- Automatically crop the original reference photograph to the region enclosed by the red box.
- Enlarge the cropped image to fit the available reference image display area, so users do not need to manually zoom or reposition it during fine adjustment.

## 6. Final Confirmation and Download

- Provide a 「完了・ダウンロード」 action after the user finishes all manual adjustments.
- Allow users to download only the final delivery-ready folder, preserving the existing required filenames, file formats, and directory structure.
- Do not include logs, run records, or intermediate processing files in the user download.

## 7. Server-Side Records

- Continue storing complete processing results, logs, run records, and historical files on the server, as in the current application.
- Associate processing history with the username.
- Investigate whether it is possible to record which client computer or internal network IP address initiated each processing run.
- If available, include this information in the server-side processing records.
