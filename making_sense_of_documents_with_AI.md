# Making Sense of Documents with AI

Invoices, bills, and receipts are transactional documents we deal with day-to-day. Extracting specific information from them, based on our requirements, can be a tedious task, especially when these documents contain much more information than we actually need. To simplify this process, I explored two different approaches to achieve the same objective: extracting relevant information from these documents. In this article, we explore two approaches to the same problem, examine how each processes a document, and assess how closely their extracted results align.

## Breaking down the problem

Every problem we encounter can be approached more effectively by first understanding the desired outcome before questioning how to achieve the final results. For the task at hand, the main objective is to extract relevant information such as the merchant name, transaction amount, receipt number, and date from the provided image.

While this might seem like a straightforward task, an invoice contains a variety of information, and identifying the necessary details requires more than just simplifying the document. The best approach is to use a problem decomposition method. This strategy breaks down the large task of invoice information extraction into smaller, manageable parts: processing the input image, formulating instructions to extract the relevant information, extracting the required fields, and presenting the results in a structured format.

By breaking down the problem into smaller components, we gain a clearer understanding of each stage involved and establish a solid starting point for exploring various ways to solve the problem.

## Fitting the Components Together

Both implementations start with an invoice image, but differ in how they process it. The first separates text recognition from information extraction, while the second uses a multimodal model to handle the image directly.

In the first implementation, I used **PaddleOCR** to detect and recognise English text using the PP-OCRv4 model.

```python
ocr_model = PaddleOCR(lang='en', det=True, rec=True, type='ocr', ocr_version='PP-OCRv4')
```

<details data-node-type="hn-details-summary">
<summary>OCR Configurations options:</summary>
<p>PaddleOCR provides additional parameters to customise text detection and recognition. For example, <code>use_angle_cls=True</code>, along with <code>cls=True</code> when calling <code>ocr()</code>, can help handle text with different orientations. Parameters such as <code>det_db_thresh</code> and <code>det_db_box_thresh</code> can also be adjusted to influence text detection sensitivity. These settings can be useful when working with invoices that contain rotated, faint or closely spaced text. Their availability and behaviour depend on the PaddleOCR version being used.</p>
</details>

The invoice image is passed to the `ocr()` method, which returns the recognised text along with information about the detected text regions. I then combine the recognised text into a single string.

```python
result = ocr_model.ocr(img_path)
text_output = '\n'.join(text_data[0] for sublist in result for _, text_data in sublist)
```

This text is passed to **Doctran** for information extraction. Using `ExtractProperty`, I defined four required fields: merchant name, transaction amount, transaction date and receipt number. Each property includes a description specifying the expected information and format.

```python
extracted_doc = document.extract(properties=properties).execute()
results = extracted_doc.extracted_properties
```

Doctran uses these definitions to guide GPT-3.5 in extracting the required information from the recognised text.

The resulting flow is:

**Invoice Image → PaddleOCR → Recognised Text → Doctran / GPT-3.5 → Structured Information**

The second implementation takes a different route. Instead of extracting text separately, I used **GPT-4 Vision** to process the invoice image directly.

The image is first encoded in Base64 so its contents can be included in the model request. A LangChain `TransformChain` connects this preparation step to the rest of the pipeline.

I then defined a Pydantic model, `ImageInformation`, to specify the expected output fields. Each field uses `Field(description=...)` to provide additional extraction instructions.

The model invocation is handled by a function decorated with LangChain's `@chain`. It sends the extraction prompt, parser instructions and Base64-encoded image to GPT-4 Vision.

```python
@chain
def image_model(inputs: dict):
    model = ChatOpenAI(temperature=0,model="gpt-4-vision-preview",max_tokens=1024)

    msg = model.invoke([
        HumanMessage(content=[
            {"type": "text", "text": inputs["prompt"]},
            {"type": "text", "text": parser.get_format_instructions()},
            {
                "type": "image_url",
                "image_url": {
                    "url": f"data:image/jpeg;base64,{inputs['image']}"
                }
            }
        ])
    ])
    return msg.content
```

The model's response is passed through a `JsonOutputParser`, configured with the `ImageInformation` schema, to produce structured output.

Finally, the components are connected into a LangChain pipeline:

```python
vision_chain = load_image_chain | image_model | parser
```

This connects image preparation, model invocation and output parsing.

The resulting flow is:

**Invoice Image → Image Preparation → GPT-4 Vision → Structured Information**

Both implementations extract the same four fields, but distribute the processing responsibilities differently. The first uses separate models for text recognition and information extraction, while the second uses a multimodal model for both tasks.

This difference provides a starting point for examining how the components are organised within the code itself.

## Modularity and Component Design

Having a sequence of processing steps does not necessarily mean that the code is modular. What matters is how the responsibilities behind those steps are organised.

In the PaddleOCR + GPT-3.5 implementation, the workflow is largely sequential. OCR extracts the text, which is then passed to Doctran for information extraction. The extraction requirements are defined separately using `ExtractProperty`.

The GPT-4 Vision implementation makes the separation of responsibilities more explicit. Image preparation, model invocation and output parsing are handled by distinct functions and LangChain components.

For example, the following pipeline connects these components:

```python
vision_chain = load_image_chain | image_model | parser
```

Each component has a defined role, and the pipeline makes their connections visible in the code.

This brings us to an important distinction: **a processing pipeline describes how tasks are connected, whereas modularity describes how responsibilities are organised within the code.**

A modular design aims to give components clear responsibilities and interfaces, making them easier to understand, test, modify and reuse independently.

Both implementations demonstrate different ways of organising the same task. The GPT-4 Vision implementation makes some component boundaries more explicit, but that alone does not establish that it is more modular or maintainable overall. Both remain notebook-based implementations.

## Conclusion

The two implementations demonstrate that the same problem can be approached through different combinations of models, libraries and processing steps.

The first approach separates text recognition and information extraction into distinct stages. The second uses a multimodal model to process the invoice directly. Both arrive at the same goal, but the engineering decisions behind them differ.

Looking at these implementations also highlights three important aspects of building AI solutions: breaking down a problem, understanding how components fit together, and organising code through modular design.

There isn't necessarily one right way to approach a problem. The choice of architecture and tools depends on the requirements, constraints and trade-offs involved. What matters is understanding those choices rather than simply focusing on the model being used.

The interesting part of engineering is not just getting a solution to work, but understanding how and why it works.

## Project Resources

The notebooks and implementation details discussed in this article are available in the repository:

- [PaddleOCR + GPT-3.5 Notebook](https://github.com/jahnvisikligar/Computer-Vision/blob/main/PaddleOCR%2BGPT3.5/PaddleOCR%2BGPT3_5%2BLangChain.ipynb)
- [GPT-4 Vision + LangChain Notebook](https://github.com/jahnvisikligar/Computer-Vision/blob/main/LangChain%2BGPT4%20Vision/GPT4_Vision%2BLangchain.ipynb)

<div data-node-type="callout">
<div data-node-type="callout-emoji">💭</div>
<div data-node-type="callout-text"><p><strong>Thank you for reading the article!</strong><br>If you enjoyed it, you can support my work with a contribution. It helps keep Let's Talk AI going and makes room for more research, experiments and writing.</p></div>
</div>

[![GitHub Sponsors](https://img.shields.io/badge/Sponsor-GitHub-pink?style=plastic&logo=github&logoColor=white align="center")](https://github.com/sponsors/jahnvisikligar)

[![Buy Me a Coffee](https://img.shields.io/badge/Buy%20Me%20a%20Coffee-ffdd00?style=plastic&logo=buy-me-a-coffee&logoColor=black align="center")](https://www.buymeacoffee.com/jahnvis07)

[![Support via Stripe](https://img.shields.io/badge/Support-Stripe-635BFF?style=plastic&logo=stripe&logoColor=white align="center")](https://buy.stripe.com/cNifZh5Zbb5Tb3zee37kc00)

