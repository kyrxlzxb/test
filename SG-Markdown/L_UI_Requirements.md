# Landmark Icon Generator — End-User UI Requirements

Create a separate Japanese end-user UI for the existing landmark icon generation application in the same repository, while retaining the current development UI. The existing generation workflow remains unchanged except where specified below. All user-facing labels, instructions, buttons, status messages, and feedback should be in Japanese.

## 1. Password, Username, and Server-Side Records

- Before displaying the username entry page, require users to enter a password. Read the password from the `.env` file and allow access only after the correct password is entered. This is intended to prevent unintended use of the API and unnecessary costs.
- After password confirmation, require a username of 3–8 ASCII alphanumeric characters before allowing access to the application.
- Explain that the username is used only to distinguish processing records and facilitate troubleshooting. Suggested text: 「ユーザー名は処理履歴の識別および不具合調査のためにのみ使用します。半角英数字3～8文字で入力してください。」
- Keep end-user processing records separate from development records, and organize end-user records by username.
- Retain all existing server-side logs, intermediate results, and processing records. These are for internal review only; users do not need a history browsing feature.
- Hide development-oriented information, including server-side storage paths and internal processing records, from the end-user UI.

## 2. Format Selection

- Retain the two existing format options: `07` and `21mm`.
- Hide the style icon selection and upload controls.
- Automatically select the corresponding existing style icon based on the selected format. Users should not need to upload or select a style icon themselves.

## 3. Main Image Upload and Red Outline Annotation

The main image must have a valid closed red outline defining the target building before it can be used as the masked main image submitted to Claude.

### 3.1 Images without a valid closed red outline

Instead of returning an error when the uploaded photograph has no red outline or an unclosed red outline, display an interactive annotation canvas that allows the user to define the target building directly in the UI.

- Display the photograph on a canvas slightly larger than the image itself.
- Change the mouse cursor to a red pen when hovering over the annotation canvas.
- Left-click to fix the first point. As the mouse moves, display a red line extending from that point to the cursor. Left-click again to fix the next point, and repeat until the user returns to the first point to close the outline.
- Use a red line approximately 1.5–2 pixels wide.
- Right-click to undo the most recently fixed point and its associated line segment.
- Allow users to place points outside the original image boundaries, within the larger canvas. Where the outline extends outside the image, use the image boundary as part of the closed mask region.
- Once the outline is closed, display a preview of the masked image.

### 3.2 Images with an existing closed red outline

- If the uploaded photograph already contains a valid closed red outline, display the masked preview directly.
- Provide an option to redraw the outline (「赤枠を再指定」), allowing the user to draw a smaller, more precise outline within the existing outlined region to better follow the building's shape.

### 3.3 Mask confirmation

- Display both the original uploaded photograph and the masked preview, as in the existing UI.
- Require a valid closed outline and confirmation of the masked image before continuing to the existing generation workflow.

## 4. Image Upload Controls and Additional Prompts

- Allow exactly one main image and up to three additional reference images (instead of the current maximum of two).
- Each upload field must accept only one image. Clearly indicate this in Japanese, for example, 「主画像（1枚）」.
- Change the displayed image size limit from 200 MB to 5 MB, and enforce a maximum of 5 MB per image to avoid errors when calling Claude through Bedrock.
- After an image is uploaded, replace the plus icon with a clear replacement action such as 「画像を変更」 so that users do not mistake it for an option to add another image to the same field.
- Display a visible loading status near the upload field while the image is being uploaded or its preview is being prepared (e.g., 「画像を読み込み中…」).
- Display a preview after loading is complete for both the main image and each additional reference image.
- Add an optional text input for the main image, allowing the user to provide a short instruction or comment in any language. Include it in the prompt, as with the existing additional reference image comments.
- Retain the existing individual prompt/comment functionality for additional reference images and extend it to all three images.
- Provide clear visual confirmation when a prompt/comment has been confirmed by pressing Enter, for example, a green input state or a Japanese confirmation message. Users should be able to distinguish confirmed input from unconfirmed input.

## 5. Output Filename

- After the main image mask is confirmed, display a filename input labelled 「保存時のファイル名」.
- Prepopulate the input with the original main photograph's filename without its extension. Show this as a light-gray default value before editing, while keeping the original name available for editing when the user focuses on the field.
- If the user does not modify the filename, use the original main photograph's filename.
- Allow users to change and confirm the filename, and provide visible confirmation when the change is accepted.
- Use this filename for all final downloadable icons, without adding size or day/night suffixes. Apply only the appropriate output file extension.

## 6. Execution Controls and Processing Status

- Retain the existing generation workflow: Claude Opus generates the dedicated prompt, GPT Image generates the image, and Python converts it into the required pixel icons.
- Once the user starts processing, disable all buttons except the Stop button until processing ends.
- Provide a Stop button (「停止」) so that users can stop processing if they notice an incorrect input and avoid unnecessary further API calls.
- Display a status area showing the actual current processing stage in Japanese.
- Include an animated running indicator so users can clearly distinguish active processing from a frozen page. Processing may take approximately 2–5 minutes.

## 7. Final Result Display

Simplify the final result display for end users:

- For `07`, display only the three final icons at their original output sizes.
- For `21mm`, display only the six final day/night icons at their original output sizes.
- Do not display the intermediate 1024-pixel PNG generated by GPT Image, as it does not represent the final icon appearance.
- Retain the existing enlarged yellow-background transparency preview for the three sizes (the daytime icons for `21mm`). This allows users to visually check for unintended transparent holes within the building.
- Retain the existing background color check and transparency color check. Display their successful results in green, for example, 「背景色チェック：PASS　透過色チェック：PASS」, when both checks have passed.
- Arrange the final result section in this order:
  1. Final icons at their original sizes.
  2. Download button (「ダウンロード」), immediately below the icons and accessible without further scrolling to the check section.
  3. Background color and transparency color check results.
  4. Yellow-background transparency preview.

## 8. Download Package and Directory Structure

The downloadable ZIP must contain only the final icon files in the required delivery directory structure. Do not include logs, intermediate images, prompts, or other internal processing records.

Retain the current complete server-side output and records, including the existing size-specific filenames. Separately prepare the delivery directory by collecting the final icons, renaming them to the confirmed output filename, and placing them in the following directory structure.

All icon files within a delivery package must have the same base filename, without size or day/night suffixes.

### 8.1 `21mm` format — six PNG files

```text
YYMMDD/
└── dmk/
    ├── day/
    │   └── PNG/
    │       ├── dmk_32/
    │       │   └── <filename>.png
    │       ├── dmk_64/
    │       │   └── <filename>.png
    │       └── dmk_128/
    │           └── <filename>.png
    └── night/
        └── PNG/
            ├── dmk_32/
            │   └── <filename>.png
            ├── dmk_64/
            │   └── <filename>.png
            └── dmk_128/
                └── <filename>.png
```

Place the corresponding day/night icon of 32, 64, or 128 pixels in each directory.

### 8.2 `07` format — three BMP files

```text
YYMMDD/
└── dmk/
    └── BMP/
        ├── dmk_16/
        │   └── <filename>.bmp
        ├── dmk_32/
        │   └── <filename>.bmp
        └── dmk_64/
            └── <filename>.bmp
```

Place the corresponding 16-, 32-, or 64-pixel BMP icon in each directory.

For both formats, the downloaded ZIP should contain the six-digit date directory as its top-level directory. Preserve the directory names and capitalization shown above.
