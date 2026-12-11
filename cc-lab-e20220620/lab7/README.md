# Cloud Lab 7 Submission — API Gateway and DynamoDB

[Instructor instructions](https://github.com/RathpiseyAlpha/ITC-I5GIC-CC/blob/main/labs/lab7/lab7-instruction.md) · [Official report template](https://github.com/RathpiseyAlpha/ITC-I5GIC-CC/blob/main/labs/lab7/README.md)

- **Student name:** Peng Seyha
- **Student ID:** e20220620
- **Learner Lab user name:** `user5623008=PENG_SEYHA`
- **Date completed:** 2026-12-11

---

The seven screenshots were captured in the AWS Academy console in **US East (N. Virginia)** before cleanup. Each shows the Learner Lab user name in the upper-right corner. The console links and commands below document how the evidence was collected.

## 1. DynamoDB table

![Fruits table](images/01-dynamodb-table.png)

Capture `01-dynamodb-table.png` from the **Overview** tab. Keep the table name `Fruits`, status **Active**, partition key `Name` (String), and sort key `Color` (String) visible. [Fruits table](https://us-east-1.console.aws.amazon.com/dynamodbv2/home?region=us-east-1#table?name=Fruits)

## 2. Table items

![Items in the Fruits table](images/02-dynamodb-items.png)

Capture `02-dynamodb-items.png` under **Explore table items** with `Name`, `Color`, and `Flavor` visible for all four records. If the list is empty, select `Fruits` and run a **Scan** with no filter. [Fruits item explorer](https://us-east-1.console.aws.amazon.com/dynamodbv2/home?region=us-east-1#item-explorer?table=Fruits)

The population script inserted Apple/Red, Apple/Green, and Lemon/Yellow. A strongly consistent scan after the API tests confirmed the following records.

| Name | Color | Flavor |
| --- | --- | --- |
| Apple | Green | Sour |
| Apple | Red | Sweet |
| Grapes | Green | Sour |
| Lemon | Yellow | Sour |

## 3. REST API resources

![API resources and methods](images/03-api-resources.png)

Capture `03-api-resources.png` on **Resources**. Expand the tree so `/fruit` with **POST** and its `/{name}` child with **GET** are both visible. [FruitsAPI resources](https://us-east-1.console.aws.amazon.com/apigateway/main/apis/4ljtgbzlsg/resources?api=4ljtgbzlsg&region=us-east-1)

The Regional REST API used direct AWS service integrations. Both integration HTTP methods were POST and used `LabRole`. The public GET called DynamoDB `GetItem`. The public POST called `PutItem` and used the `AddFruit` model for `application/json`.

## 4. GET mapping template

![GET mapping template](images/04-get-mapping-template.png)

Capture `04-get-mapping-template.png` by selecting **GET** under `/fruit/{name}`, opening **Integration request**, then expanding **Mapping templates** and `application/json`. If the body is visible only in **Edit**, open it for the screenshot and exit without saving. Include the full template showing `Fruits`, `$input.params('name')`, and `$input.params('color')`. [GET method](https://us-east-1.console.aws.amazon.com/apigateway/main/apis/4ljtgbzlsg/resources/ifur8u/methods/GET?api=4ljtgbzlsg&region=us-east-1) · [Resources fallback](https://us-east-1.console.aws.amazon.com/apigateway/main/apis/4ljtgbzlsg/resources?api=4ljtgbzlsg&region=us-east-1)

I read back both deployed request templates and the `AddFruit` schema and matched them to the instructor's source.

## 5. POST /fruit

![POST request](images/05-post-request.png)

In CloudShell, print the `new_fruit` block and run `python3 add_fruit.py` using the commands below. Capture `05-post-request.png` with the command, the Grapes/Green/Sour payload, the POST response, and the follow-up GET response all visible. Expand the CloudShell pane to fit the output. [CloudShell](https://us-east-1.console.aws.amazon.com/cloudshell/home?region=us-east-1)

`POST /fruit` returned HTTP 200 and `{}`. The script then called `GET /fruit/Grapes?color=Green`, which returned HTTP 200 with `Grapes / Green / Sour`.

## 6. GET /fruit/{name}

![GET request](images/06-get-request.png)

Run `python3 get_fruit.py` in CloudShell. Capture `06-get-request.png` with the command and the JSON item showing `Apple / Red / Sweet`. [CloudShell](https://us-east-1.console.aws.amazon.com/cloudshell/home?region=us-east-1)

`GET /fruit/Apple?color=Red` returned HTTP 200 with the DynamoDB item for `Apple / Red / Sweet`.

<details>
<summary>Recorded HTTP requests and JSON responses</summary>

```text
GET /fruit/Apple?color=Red → HTTP 200
Response {"Item": {"Flavor": {"S": "Sweet"}, "Name": {"S": "Apple"}, "Color": {"S": "Red"}}}

POST /fruit → HTTP 200
Request  {"name": "Grapes", "color": "Green", "flavor": "Sour"}
Response {}

GET /fruit/Grapes?color=Green → HTTP 200
Response {"Item": {"Flavor": {"S": "Sour"}, "Name": {"S": "Grapes"}, "Color": {"S": "Green"}}}

GET /fruit/Apple → HTTP 400
Response {"message": "Missing required request parameters: [color]"}
```

</details>

## 7. Stage and Invoke URL

![Stage v1](images/07-stage.png)

Capture `07-stage.png` on **Stages**. Select `v1` and include both the stage name and the full **Invoke URL**. [FruitsAPI stages](https://us-east-1.console.aws.amazon.com/apigateway/main/apis/4ljtgbzlsg/stages?api=4ljtgbzlsg&region=us-east-1)

Deployment ID `hzxcds` · Invoke URL `https://4ljtgbzlsg.execute-api.us-east-1.amazonaws.com/v1`

## Scripts

- [populate_table.py](populate_table.py)
- [get_fruit.py](get_fruit.py)
- [add_fruit.py](add_fruit.py)

In CloudShell, run `mkdir -p ~/lab7 && cd ~/lab7`, then use **Actions → Upload file** to upload each of the three local scripts into that directory. If the upload goes to your home directory, move the three files into `~/lab7`. Run the following commands there.

```bash
python3 -c 'import requests' || pip3 install --user requests

# Optional. The three base records are already present.
# python3 populate_table.py

# 05-post-request.png
sed -n '/^new_fruit = {/,/^}/p' add_fruit.py
python3 add_fruit.py

# 06-get-request.png
python3 get_fruit.py
```

Rerunning `add_fruit.py` writes the same `Grapes / Green` key with the same values and returns both responses again.

---

## Questions

1. `Apple / Red` and `Apple / Green` are two separate items. Why does DynamoDB accept two items with the same `Name`?

   DynamoDB uses the pair `Name` and `Color` as the primary key. The two Apple records have the same partition key and different sort keys.
2. Your API's `GET` method sends a `POST` request to DynamoDB. Explain why.

   The client-facing GET looks up a fruit. DynamoDB exposes the `GetItem` action through an AWS API that accepts a POST with the table name and key in a JSON body. API Gateway sends that POST using `LabRole`.
3. What does a mapping template do? Use your GET template as the example: where does each value come from?

   The GET template builds the DynamoDB `GetItem` JSON payload. It sets `TableName` to the literal `Fruits`. It reads `name` from the path and `color` from the query string, then puts them into the DynamoDB string fields `Key.Name.S` and `Key.Color.S`.
4. What happened when you called `GET /fruit/Apple` **without** the `color` parameter? Why?

   It returned HTTP 400 with `Missing required request parameters: [color]`. The GET method marks `color` required and uses a request-parameter validator, so API Gateway rejected the request before calling DynamoDB.
5. This API has no server and no Lambda function. Name one advantage and one limit of integrating API Gateway directly with DynamoDB.

   Direct integration removes a compute layer to deploy and maintain. It is harder to implement complex business rules or coordinate several backend calls in a single request.

## Problems and how I solved them (optional)

The local Python environment lacked `boto3`. I installed it in a temporary virtual environment and ran the instructor's unchanged population script against the active table. For the CLI configuration, I added a GET request-parameter validator so the required `color` flag is enforced at runtime. I configured HTTP 200 passthrough and separate 400/502 integration responses for DynamoDB errors.

## AI note (optional)

The assistant suggested verifying the new item independently of API Gateway. I ran a strongly consistent DynamoDB scan and confirmed `Grapes / Green / Sour` alongside the three original records.

## Clean up

After verifying all seven screenshots, I deleted `FruitsAPI` (`4ljtgbzlsg`) first. API Gateway returned `NotFoundException` when I checked for it. I then deleted `Fruits`, waited for the table to disappear, and confirmed DynamoDB returned `ResourceNotFoundException`.

- [x] `FruitsAPI` deleted.
- [x] `Fruits` table deleted.
