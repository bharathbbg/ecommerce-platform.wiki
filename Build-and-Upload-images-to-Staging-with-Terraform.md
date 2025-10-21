## Step-by-Step Deployment Guide
**1. Build and Tag Docker Images for GCR**

*First, build your Docker images and tag them for Google Container Registry:*
 
    # Navigate to each service directory and build images
    cd /home/bharathbg/workspace/ecommerce-application/order-service
    docker build -t gcr.io/ecommerce-platform-475712/order-service:latest .
    cd /home/bharathbg/workspace/ecommerce-application/delivery-service
    docker build -t gcr.io/ecommerce-platform-475712/delivery-service:latest .
    cd /home/bharathbg/workspace/ecommerce-application/inventory-service
    docker build -t gcr.io/ecommerce-platform-475712/inventory-service:latest . 

**2. Configure Docker for GCR Authentication**

    # Configure Docker to use gcloud as a credential helper
    gcloud auth configure-docker

**3. Push Images to Google Container Registry**

    # Push all three service images
    docker push gcr.io/ecommerce-platform-475712/order-service:latest
    docker push gcr.io/ecommerce-platform-475712/delivery-service:latest
    docker push gcr.io/ecommerce-platform-475712/inventory-service:latest

**4. Set Up GCP Authentication**

    # Authenticate with GCP
    gcloud auth login
    gcloud auth application-default login

    # Set your project
    gcloud config set project ecommerce-platform-475712

**5. Enable Required GCP APIs**
 
    # Enable necessary Google Cloud APIs
    gcloud services enable container.googleapis.com
    gcloud services enable compute.googleapis.com
    gcloud services enable sqladmin.googleapis.com
    gcloud services enable redis.googleapis.com
    gcloud services enable servicenetworking.googleapis.com

**6. Initialize and Apply Terraform**

    # Navigate to the Terraform directory
    cd /home/bharathbg/workspace/ecommerce-application/ecommerce-platform-config/terraform

    # Initialize Terraform
    terraform init

    # Review the planned changes
    terraform plan -var-file=staging.tfvars

    # Apply the configuration
    terraform apply -var-file=staging.tfvars

*Note: The apply process will take 15-30 minutes as it creates GKE cluster, Cloud SQL PostgreSQL instance, MongoDB VM instance, Redis cache, VPC and networking components and Kubernetes deployments.*

**Alternatively, this can be applied in Stages**
*Apply in this order to avoid dependency issues:

    * Network resources first
    * GKE cluster
    * Database resources
    * Kubernetes deployments last*

    # Network first
    terraform apply -target=module.network -var-file=staging.tfvars

    # GKE cluster
    terraform apply -target=google_container_cluster.primary -var-file=staging.tfvars
    terraform apply -target=google_container_node_pool.primary_nodes -var-file=staging.tfvars

    # Databases
    terraform apply -target=google_sql_database_instance.postgres -var-file=staging.tfvars
    terraform apply -target=google_redis_instance.cache -var-file=staging.tfvars
    terraform apply -target=google_compute_instance.mongodb -var-file=staging.tfvars

    # Finally apply everything else
    terraform apply -var-file=staging.tfvars

**7. Configure kubectl to Access the GKE Cluster**

    # Get cluster credentials
    gcloud container clusters get-credentials ecommerce-platform-gke \
        --region asia-south1 \
        --project ecommerce-platform-475712

**8. Verify Deployments**

    # Check if all pods are running
    kubectl get pods -n ecommerce-platform

    # Check services
    kubectl get services -n ecommerce-platform

    # Check deployments
    kubectl get deployments -n ecommerce-platform

*If services are not found, use these commands to deploy*

    kubectl apply -f ../k8s/order-service.yaml
    kubectl apply -f ../k8s/inventory-service.yaml
    kubectl apply -f ../k8s/delivery-service.yaml

**9. Initialize Database Schemas**

*You'll need to run database migrations for PostgreSQL. Create a migration job or connect to the Cloud SQL instance:*

    # Get the Cloud SQL instance connection name
    terraform output postgres_instance_connection_name

    # Connect using Cloud SQL proxy (install if needed)
    cloud_sql_proxy -instances=<CONNECTION_NAME>=tcp:5432 &

    # Run migrations for each database
    # For order-service
    psql -h localhost -U order_user -d order_db < /path/to/order-schema.sql

    # For delivery-service
    psql -h localhost -U delivery_user -d delivery_db < /path/to/delivery-schema.sql

**10. Test Your Services**

    # Get the external IP of your services (if LoadBalancer type)
    kubectl get services -n ecommerce-platform

    # Or port-forward to test locally
    kubectl port-forward -n ecommerce-platform service/order-service 8080:8080
    kubectl port-forward -n ecommerce-platform service/delivery-service 8081:8081
    kubectl port-forward -n ecommerce-platform service/inventory-service 8082:8082

    # Test health endpoints
    curl http://localhost:8080/health
    curl http://localhost:8081/health
    curl http://localhost:8082/health

**11. Monitor Logs**

    # View logs for each service
    kubectl logs -n ecommerce-platform -l app=order-service --tail=100 -f
    kubectl logs -n ecommerce-platform -l app=delivery-service --tail=100 -f
    kubectl logs -n ecommerce-platform -l app=inventory-service --tail=100 -f


## Cleanup
*Once testing is done destroy all resources which were created*

    # Destroy all resources to avoid costs
    cd /home/bharathbg/workspace/ecommerce-application/ecommerce-platform-config/terraform
    terraform destroy -var-file=staging.tfvars

*Correct order of full cleanup*

    terraform destroy -target=google_redis_instance.cache -var-file=staging.tfvars -auto-approve
    terraform destroy -target=google_sql_database_instance.postgres -var-file=staging.tfvars -auto-approve
    terraform destroy -target=google_compute_instance.mongodb -var-file=staging.tfvars -auto-approve
    terraform destroy -target=google_service_networking_connection.private_vpc_connection -var-file=staging.tfvars -auto-approve
    terraform destroy -target=google_compute_global_address.private_ip_address -var-file=staging.tfvars -auto-approve
    terraform destroy -target=google_compute_subnetwork.gke_subnet -var-file=staging.tfvars -auto-approve
    terraform destroy -target=google_compute_subnetwork.app_subnet -var-file=staging.tfvars -auto-approve
    terraform destroy -target=google_compute_firewall.internal -var-file=staging.tfvars -auto-approve
    terraform destroy -target=google_compute_firewall.ssh -var-file=staging.tfvars -auto-approve
    terraform destroy -target=google_compute_firewall.mongodb -var-file=staging.tfvars -auto-approve
    terraform destroy -target=google_compute_network.vpc -var-file=staging.tfvars -auto-approve
    terraform destroy -var-file=staging.tfvars -auto-approve

*If VPC cleanup fails, remove it manually.*

    # List all VPC peering connections
    gcloud compute networks peerings list \
    --network=ecommerce-platform-vpc \
    --project=ecommerce-platform-475712

    # Delete the service networking peering connection
    gcloud compute networks peerings delete servicenetworking-googleapis-com \
    --network=ecommerce-platform-vpc \
    --project=ecommerce-platform-475712

    # Verify it's gone
    gcloud compute networks peerings list \
    --network=ecommerce-platform-vpc \
    --project=ecommerce-platform-475712

    # Remove from Terraform state to avoid conflicts
    terraform state rm google_service_networking_connection.private_vpc_connection

    # Now continue destroying other resources
    terraform destroy \
      -target=google_compute_global_address.private_ip_address \
      -var-file=staging.tfvars \
      -auto-approve

    # Destroy remaining resources
    terraform destroy -var-file=staging.tfvars -auto-approve