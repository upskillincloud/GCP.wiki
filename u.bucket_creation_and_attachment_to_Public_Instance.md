![image](https://github.com/user-attachments/assets/52eb0ff7-c3c8-43d9-832f-5051d3974f59)

![image](https://github.com/user-attachments/assets/f68293e5-4e99-4888-8bd2-d54625bcba36)

![image](https://github.com/user-attachments/assets/0e21e77c-ddb1-4147-8885-40b019d94c06)

![image](https://github.com/user-attachments/assets/2db76614-1c17-4fc8-8ee4-2bdb0393e276)

![image](https://github.com/user-attachments/assets/3105cf82-16fd-4da7-9a2f-6f532a9197d1)

![image](https://github.com/user-attachments/assets/ff891e4c-4530-435e-8fef-5fd906b8a5e7)

![image](https://github.com/user-attachments/assets/57bed435-3fba-452c-8362-fe5abcb64063)


## list bucket

```
gsutil ls
```
![image](https://github.com/user-attachments/assets/fb6dd54e-d570-4030-8b5b-4b2115035fef)


## To Access files in a bucket

```
gsutil ls gs://test-bucketforinstance1/
```

![image](https://github.com/user-attachments/assets/b490d3fb-de8c-4c86-a175-ee338e6c2ae7)


## To Copy file from Bucket to Local Storage

```
gsutil cp gs://test-bucketforinstance1/sample.xlsx .
```

![image](https://github.com/user-attachments/assets/3a281dcb-0bb9-4b10-a450-b228434fe61a)

## To Copy file from local volume to object Storage

```
gsutil cp sample1.xlsx gs://test-bucketforinstance1/
```

### Error

![image](https://github.com/user-attachments/assets/9f06b33f-8f1b-4f05-aa2b-b635d171a11f)


This is due to role assigned to service account through which COmpute is accessing

![image](https://github.com/user-attachments/assets/967ea0eb-fe42-4e4c-a8cc-4565f2cfd343)

#### Stop the VM to edit the role for service account

![image](https://github.com/user-attachments/assets/ca59d31f-9a0c-4b9d-9c27-f6097ad762e8)

#### Click on Edit and set the full access for storage.

![image](https://github.com/user-attachments/assets/888ff777-9d6e-4469-bc2e-8b31e447253b)

![image](https://github.com/user-attachments/assets/abbb1d94-6956-4108-8577-977c60c441d6)

![image](https://github.com/user-attachments/assets/dd9f5526-425e-4562-acb3-dcaaaf9084a5)

#### Start the instance

![image](https://github.com/user-attachments/assets/e490c00e-50e3-4ea8-9724-28e9b7f5b211)


#### Remove gsutil cache

As the checnges are not reflecting, ew need to remove the gsutil cache

```
cd .gsutil
rm gcecredcache
```
![image](https://github.com/user-attachments/assets/0086ead5-a793-4c6e-b612-80cbc32eef6a)


if still issue then remove all content inside gsutil

```
cd .gsutil
rm -rf *
```

![image](https://github.com/user-attachments/assets/0e9a489d-1a5d-4f26-8dde-83a095adc8df)


#### Transfer the file to storage

```
gsutil cp sample1.xlsx gs://test-bucketforinstance1/
```

![image](https://github.com/user-attachments/assets/8e2e207d-23dd-42a6-b7e6-bcccf0ca45eb)


![image](https://github.com/user-attachments/assets/68dd9da5-292c-4759-ad23-6158181d7a80)

## This connectivity was possible due to private google access.

![image](https://github.com/user-attachments/assets/cbd1c6e9-3ac8-4d38-bb63-8bd993df8eec)












