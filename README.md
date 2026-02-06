```python
from pdf2image import convert_from_path
from paddleocr import PaddleOCR
from PIL import Image
import re
import os

ocr = PaddleOCR(use_angle_cls=True, lang='ar') 

def extract_fields_from_pdf(pdf_path):
    images = convert_from_path(pdf_path)
    
    extracted_data = {
        'الاسم': None,
        'السن': None,
        'التليفون': None,
        'التاريخ': None
    }
    
    for page_num, image in enumerate(images, start=1):
        temp_image_path = f'temp_page_{page_num}.jpg'
        image.save(temp_image_path)
        
        ocr_results = ocr.ocr(temp_image_path)
        
        full_text_parts = []
        if ocr_results and ocr_results[0]:  
            for line in ocr_results[0]:
                if line and len(line) > 1 and line[1][1] > 0.4:  
                    full_text_parts.append(line[1][0])
        
        full_text = ' '.join(full_text_parts).strip()
        
        name_match = re.search(r'(?:الاسم|الأسم|اسم|الاسم\s*[:؛.]?)\s*([^\d\n:؛]{3,})', full_text, re.UNICODE | re.IGNORECASE)
        if name_match:
            extracted_data['الاسم'] = name_match.group(1).strip()
        
        age_match = re.search(r'(?:السن|العمر|سن)\s*[:؛.]?\s*([٠-٩\d]{1,3})', full_text, re.UNICODE)
        if age_match:
            extracted_data['السن'] = age_match.group(1).strip()
        
        phone_match = re.search(r'(?:التليفون|التلفون|موبايل)\s*[:؛.]?\s*([٠-٩\d\s\-\+•.]{8,})', full_text, re.UNICODE)
        if phone_match:
            extracted_data['التليفون'] = phone_match.group(1).strip().replace(' ', '')
        
        date_match = re.search(r'(?:التاريخ|تاريخ)\s*[:؛.]?\s*([٠-٩\/\-\. ]{6,})', full_text, re.UNICODE)
        if date_match:
            extracted_data['التاريخ'] = date_match.group(1).strip()
        
        os.remove(temp_image_path)
        
        if all(extracted_data.values()):
            break
    
    return extracted_data

if __name__ == "__main__":
    pdf_path = 'ilovepdf_merged.pdf'
    try:
        results = extract_fields_from_pdf(pdf_path)
        print("Extracted fields:")
        for key, value in results.items():
            print(f"{key}: {value}")
    except Exception as e:
        print(f"Error during extraction: {e}")
```
