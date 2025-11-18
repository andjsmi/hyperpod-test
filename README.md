## Training a pre-built SageMaker image

1. In the workshop studio page, on the left panel, click on "Open AWS console (us-west-2)" to start up a provisioned, sandbox AWS account

2. Navigate to SageMaker AI -> Studio -> Code Editor

3. Open a terminal

4. Clone the workshop

```
git clone https://github.com/andjsmi/hyperpod-test.git

cd hyperpod-test
```

5. Set-up access to EKS cluster

    5.1. Fetch the S3 Bucket 

    ```
    S3_BUCKET=$(aws s3 ls | grep 'sagemaker-hyperpod-eks-bucket' | awk '{print $3}')
    echo $S3_BUCKET
    ```

    5.2. Run the script to create a JSON file called my_iam_policy.json

    ```
    cat > my_iam_policy.json <<EOF
    {
    "Version": "2012-10-17",
    "Statement": [
        {
        "Effect": "Allow",
        "Action": "s3:*",
        "Resource": [
            "arn:aws:s3:::${S3_BUCKET}",
            "arn:aws:s3:::${S3_BUCKET}/*"
        ]
        }
    ]
    }
    EOF
    ```

    5.3. Create the IAM policy and extract the ARN

    ```
    POLICY_ARN=$(aws iam create-policy \
        --policy-name hyperpod-test-serviceaccount-policy \
        --policy-document file://my_iam_policy.json \
        --query 'Policy.Arn' \
        --output text)
    ```

    5.4. Create an IAM role

    ```
    eksctl utils associate-iam-oidc-provider \
        --cluster=sagemaker-hyperpod-eks-cluster \
        --region=us-west-2 \
        --approve

    eksctl create iamserviceaccount \
        --name eks-s3-training-access \
        --namespace default \
        --cluster sagemaker-hyperpod-eks-cluster \
        --role-name eks-s3-training-access-role \
        --attach-policy-arn $POLICY_ARN \
        --approve
    ```



6. Verify kubectl access

    Run the aws eks [update-kubeconfig](https://awscli.amazonaws.com/v2/documentation/api/latest/reference/eks/update-kubeconfig.html) command to update your local kube config file (located at ~/.kube/config) with the credentials and configuration needed to connect to your EKS cluster using the kubectl command.

    ```
    EKS_CLUSTER_NAME=sagemaker-hyperpod-eks-cluster
    aws eks update-kubeconfig --name $EKS_CLUSTER_NAME
    ```

    Verify the connection to the EKS with this command:

    ```
    kubectl config current-context 
    ```
    You should see output like below:
    ```
    arn:aws:eks:us-west-2:xxxxxxxx:cluster/hyperpod-eks-cluster
    ```

    Check what is running on the cluster

    ```
    kubectl get svc
    ```
    You should see output like below:
    ```
    NAME             TYPE        CLUSTER-IP   EXTERNAL-IP PORT(S)   AGE
    kubernetes   ClusterIP   10.100.0.1   <none>      443/TCP   1m
    ```

7. Deploy training workload

    7.1. Uploading sourcedir.tar.gz to S3 bucket

        What’s in sourcedir.tar.gz and why doing this way? By using design, data scientists no longer need to re-build the package every time when they want to install new packages, or changing training scripts. Instead, they only need to update the S3 object.

        * requirements.txt: to add all the required packages into the container. 
        * train.py:
        * train.sh:
        ```
        aws s3 cp sourcedir.tar.gz s3://$BUCKET_NAME/hyperpod-prebuilt/
        ```

    7.2. Create a file called trainer.yaml using a template YAML file

        SOURCE_DIR_S3_PATH="s3://${S3_BUCKET}/hyperpod-prebuilt/sourcedir.tar.gz"

        sed "s|\$SAGEMAKER_SUBMIT_DIRECTORY|$SOURCE_DIR_S3_PATH|g" trainer.yaml.template > trainer.yaml

    7.3. Submit the training job

        ```
        kubectl apply -f trainer.yaml
        ```
        You should see output like below:
        ```
        pytorchjob.kubeflow.org/pytorch-prebuilt created
        ```

    7.4. Withdraw/delete the training job

        Note: If you find any error in the monitor section below, you need to withdraw the job. Once the job is fixed, you can resubmit the job

        ```
        kubectl delete -f trainer.yaml
        ```

8. Monitoring the job

    To see the status of your job, use the commands below:
    ```
    kubectl get pytorchjob
    kubectl get pods
    ```

    You should see output like below:
    ```
    NAME                        READY   STATUS    RESTARTS   AGE
    pytorch-prebuilt-worker-0   0/1     Pending   0          93s
    pytorch-prebuilt-worker-1   0/1     Pending   0          93s
    ```

    During runtime, you can debug using below commands:

    8.1. job running status

        ```
        kubectl describe pytorchjob
        ```

    8.2. Node logs (In case you have more than one node)

        ```
        kubectl describe nodes
        ```

    8.3. Check individual pod logs

        ```
        kubectl logs pytorch-prebuilt-worker-0 -c script-downloader
        kubectl logs pytorch-prebuilt-worker-0
        ```

9. To stop the current training job, use the following command

```
kubectl delete -f trainer.yaml
```

## POC - Execute Hyperpod training job using hydra

This is a POC created to show you how you can utilise your existing hydra framework to submit a SageMaker Hyperpod training job.
Files to play close attention with this is:
    * run_hyperpod.py
    * conf/config.yaml
    * conf/training_job.yaml.template
    * job.yaml

1. Install the dependencies

```
pip install hydra-core jinja2 sagemaker boto3

```
2. Modify ``conf/config.yaml`` to where your code and model sits in S3

3. Run the python file that's utilising hydra
```
python run_hyperpod.py
```

3. Debug commands
```
kubectl get pods
kubectl logs test-job-worker-0 -c script-downloader
kubectl logs test-job-worker-0
```

4. Withdraw/delete the training job
```
kubectl delete -f job.yaml
```