**关键：您必须按顺序完成这些步骤。不要跳过直接编写代码。**

如果您需要填写 PDF 表单，首先检查 PDF 是否有可填写的表单字段。从该文件所在目录运行此脚本：
 `python scripts/check_fillable_fields <file.pdf>`，根据结果转到“可填写字段”或“不可填写字段”并遵循这些说明。

# 可填写字段
如果 PDF 有可填写的表单字段：
- 从该文件所在目录运行此脚本：`python scripts/extract_form_field_info.py <input.pdf> <field_info.json>`。它将创建一个包含以下格式字段列表的 JSON 文件：
```
[
  {
    "field_id": (字段的唯一 ID),
    "page": (页码，基于 1),
    "rect": ([左, 下, 右, 上] PDF 坐标中的边界框, y=0 是页面底部),
    "type": ("text", "checkbox", "radio_group", or "choice"),
  },
  // 复选框有 "checked_value" 和 "unchecked_value" 属性：
  {
    "field_id": (字段的唯一 ID),
    "page": (页码，基于 1),
    "type": "checkbox",
    "checked_value": (设置字段为此值以选中复选框),
    "unchecked_value": (设置字段为此值以取消选中复选框),
  },
  // 单选组有一个 "radio_options" 列表，包含可能的选择。
  {
    "field_id": (字段的唯一 ID),
    "page": (页码，基于 1),
    "type": "radio_group",
    "radio_options": [
      {
        "value": (设置字段为此值以选择此单选选项),
        "rect": (此选项的单选按钮的边界框)
      },
      // 其他单选选项
    ]
  },
  //由于多选字段有一个 "choice_options" 列表，包含可能的选择：
  {
    "field_id": (字段的唯一 ID),
    "page": (页码，基于 1),
    "type": "choice",
    "choice_options": [
      {
        "value": (设置字段为此值以选择此选项),
        "text": (选项的显示文本)
      },
      // 其他选择选项
    ],
  }
]
```
- 使用此脚本（从该文件所在目录运行）将 PDF 转换为 PNG（每页一张图像）：
`python scripts/convert_pdf_to_images.py <file.pdf> <output_directory>`
然后分析图像以确定每个表单字段的用途（确保将边界框 PDF 坐标转换为图像坐标）。
- 创建一个 `field_values.json` 文件，采用以下格式，包含每个字段要输入的值：
```
[
  {
    "field_id": "last_name", // 必须匹配来自 `extract_form_field_info.py` 的 field_id
    "description": "用户的姓氏",
    "page": 1, // 必须匹配 field_info.json 中的 "page" 值
    "value": "Simpson"
  },
  {
    "field_id": "Checkbox12",
    "description": "如果用户已满 18 岁，则选中复选框",
    "page": 1,
    "value": "/On" // 如果这是一个复选框，使用它的 "checked_value" 值来选中它。如果它是一个单选按钮组，使用 "radio_options" 中的 "value" 值之一。
  },
  // 更多字段
]
```
- 从该文件所在目录运行 `fill_fillable_fields.py` 脚本以创建一个填写好的 PDF：
`python scripts/fill_fillable_fields.py <input pdf> <field_values.json> <output pdf>`
此脚本将验证您提供的字段 ID 和值是否有效；如果它打印错误消息，请更正相应的字段并重试。

# 不可填写字段
如果 PDF 没有可填写的表单字段，您需要直观地确定应添加数据的位置并创建文本注释。**完全**按照以下步骤操作。您必须执行所有这些步骤以确保表单准确完成。每一步的详细信息如下。
- 将 PDF 转换为 PNG 图像并确定字段边界框。
- 创建一个包含字段信息和显示边界框的验证图像的 JSON 文件。
- 验证边界框。
- 使用边界框填写表单。

## 第 1 步：视觉分析 (必需)
- 将 PDF 转换为 PNG 图像。从该文件所在目录运行此脚本：
`python scripts/convert_pdf_to_images.py <file.pdf> <output_directory>`
脚本将为 PDF 中的每一页创建一个 PNG 图像。
- 仔细检查每个 PNG 图像，并识别所有表单字段和用户应输入数据的区域。对于用户应输入文本的每个表单字段，确定的表单字段标签及用户应输入文本的区域的边界框。标签和输入边界框**不得相交**；文本输入框应仅包含应输入数据的区域。通常，此区域位于其标签的侧面、上面或下面。输入边界框必须足够高和宽以包含其文本。

这些是您可能看到的一些表单结构示例：

*框内标签*
```
┌────────────────────────┐
│ Name:                  │
└────────────────────────┘
```
输入区域应位于“Name”标签的右侧，并延伸到框的边缘。

*线下标签*
```
Email: _______________________
```
输入区域应位于线上方并包含其整个宽度。

*线下标签*
```
_________________________
Name
```
输入区域应位于线上方，并包含线的整个宽度。这对于签名和日期字段很常见。

*线上标签*
```
Please enter any special requests:
________________________________________________
```
输入区域应从标签底部延伸到线，并应包含线的整个宽度。

*复选框*
```
Are you a US citizen? Yes □  No □
```
对于复选框：
- 寻找小的方形框 (□) - 这些是要定位的实际复选框。它们可能位于标签的左侧或右侧。
- 区分标签文本 ("Yes", "No") 和可点击的复选框方块。
- 输入边界框应**仅**覆盖小方块，而不是文本标签。

### 第 2 步：创建 fields.json 和验证图像 (必需)
- 创建一个名为 `fields.json` 的文件，包含表单字段和边界框的信息，格式如下：
```
{
  "pages": [
    {
      "page_number": 1,
      "image_width": (第一页图像宽度，像素),
      "image_height": (第一页图像高度，像素),
    },
    {
      "page_number": 2,
      "image_width": (第二页图像宽度，像素),
      "image_height": (第二页图像高度，像素),
    }
    // 额外页面
  ],
  "form_fields": [
    // 文本字段示例。
    {
      "page_number": 1,
      "description": "应在此处输入用户的姓氏",
      // 边界框是 [左, 上, 右, 下]。标签和文本输入的边界框不应重叠。
      "field_label": "Last name",
      "label_bounding_box": [30, 125, 95, 142],
      "entry_bounding_box": [100, 125, 280, 142],
      "entry_text": {
        "text": "Johnson", // 此文本将作为注释添加到 entry_bounding_box 位置
        "font_size": 14, // 可选，默认为 14
        "font_color": "000000", // 可选，RRGGBB 格式，默认为 000000 (黑色)
      }
    },
    // 复选框示例。目标是输入边界框的正方形，而不是文本
    {
      "page_number": 2,
      "description": "如果用户超过 18 岁，应选中的复选框",
      "entry_bounding_box": [140, 525, 155, 540],  // 复选框方块上的小框
      "field_label": "Yes",
      "label_bounding_box": [100, 525, 132, 540],  // 包含 "Yes" 文本的框
      // 使用 "X" 来选中复选框。
      "entry_text": {
        "text": "X",
      }
    }
    // 额外表单字段条目
  ]
}
```

通过从该文件所在目录为每页运行此脚本来创建验证图像：
`python scripts/create_validation_image.py <page_number> <path_to_fields.json> <input_image_path> <output_image_path>`

验证图像将具有红色矩形（应输入文本的位置）和蓝色矩形（覆盖标签文本）。

### 第 3 步：验证边界框 (必需)
#### 自动相交检查
- 通过使用 `check_bounding_boxes.py` 脚本（从该文件所在目录运行）检查 fields.json 文件，验证边界框没有相交且输入边界框足够高：
`python scripts/check_bounding_boxes.py <JSON file>`

如果有错误，重新分析相关字段，调整边界框，并重复直到没有剩余错误。记住：标签（蓝色）边界框应包含文本标签，输入（红色）框不应包含。

#### 手动图像检查
**关键：在未目视检查验证图像的情况下切勿继续**
- 红色矩形必须**仅**覆盖输入区域
- 红色矩形**不得**包含任何文本
- 蓝色矩形应包含标签文本
- 对于复选框：
  - 红色矩形**必须**位于复选框方块的中心
  - 蓝色矩形应覆盖复选框的文本标签

- 如果任何矩形看起来不对，修复 fields.json，重新生成验证图像，并再次验证。重复此过程，直到边界框完全准确。


### 第 4 步：向 PDF 添加注释
从该文件所在目录运行此脚本，使用 fields.json 中的信息创建一个填写好的 PDF：
`python scripts/fill_pdf_form_with_annotations.py <input_pdf_path> <path_to_fields.json> <output_pdf_path>`
