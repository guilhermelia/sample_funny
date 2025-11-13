# 🎪 The Absolutely Ridiculous FastAPI Project Guide

> *"Because normal documentation is for boring people who wear ties"*

**⚠️ WARNING:** Following this guide EXACTLY will result in the weirdest, most specific, yet somehow functional FastAPI project ever created.

---

## 🎯 The Sacred Rules (MUST BE FOLLOWED EXACTLY)

### Rule #1: Folder Names MUST Be Ridiculously Specific

Your project structure MUST follow this EXACT naming convention (no exceptions!):

```
my-totally-not-boring-api/
│
├── 🧠 app/                                           # The brain (yes, use emoji in folder names)
│   ├── 🎭 controllers_that_control_stuff/            # Route handlers
│   │   ├── __init__.py
│   │   ├── user_goes_brrr.py                        # User endpoints (must say "brrr")
│   │   ├── post_it_like_its_hot.py                  # Post endpoints
│   │   └── auth_or_die_trying.py                    # Authentication
│   │
│   ├── 🏭 factories_that_make_things/                # Service layer
│   │   ├── __init__.py
│   │   ├── user_factory_vroom_vroom.py              # User service (must say "vroom")
│   │   └── email_sender_3000.py                     # Email service
│   │
│   ├── 🗄️ database_where_secrets_live/               # Database stuff
│   │   ├── __init__.py
│   │   ├── connection_pool_party.py                 # DB connection
│   │   ├── tables_and_chairs/                       # Models folder
│   │   │   ├── __init__.py
│   │   │   ├── user_table_fancy.py                  # User model
│   │   │   └── post_table_deluxe.py                 # Post model
│   │   │
│   │   └── repositories_of_wisdom/                  # Repository pattern
│   │       ├── __init__.py
│   │       ├── base_repo_for_lazy_devs.py          # Base repository
│   │       └── user_repo_ultimate_edition.py        # User repository
│   │
│   ├── 🎨 schemas_that_validate_life/                # Pydantic models
│   │   ├── __init__.py
│   │   ├── user_schema_validated_af.py              # User schemas (must say "af")
│   │   └── response_schema_pretty.py                # Response schemas
│   │
│   ├── 🔧 utils_and_random_stuff/                    # Utilities
│   │   ├── __init__.py
│   │   ├── password_hasher_9000.py                  # Password utilities
│   │   ├── date_formatter_supreme.py                # Date utilities
│   │   └── logger_that_judges_you.py                # Logger
│   │
│   ├── 🛡️ security_guards/                          # Security
│   │   ├── __init__.py
│   │   ├── jwt_token_magic.py                       # JWT handling
│   │   └── permission_checker_strict.py             # Permissions
│   │
│   ├── 📝 config_files_dont_touch/                   # Configuration
│   │   ├── __init__.py
│   │   └── settings_from_env.py                     # Settings
│   │
│   └── 🚀 main_app_starts_here.py                    # Main application file
│
├── 🧪 tests_that_might_pass/                         # Tests
│   ├── unit_tests_zoom_zoom/                        # Unit tests
│   │   └── test_user_factory.py
│   └── integration_tests_slow_af/                   # Integration tests
│       └── test_user_api_endpoints.py
│
├── 📚 docs_nobody_reads/                             # Documentation
│   └── api_documentation.md
│
├── 🎬 scripts_for_lazy_people/                       # Utility scripts
│   ├── init_database_carefully.py
│   └── seed_fake_data_yolo.py
│
├── 🐳 docker_stuff/                                  # Docker files
│   ├── Dockerfile.production
│   └── docker-compose.dev.yml
│
├── .env.example.dont.commit.this.please              # Env template (yes, this exact name)
├── .gitignore.seriously.use.this                     # Gitignore (yes, this exact name)
├── requirements.prod.txt                             # Production deps
├── requirements.dev.absolutely.needed.txt            # Dev deps (yes, this name)
└── README.md.read.me.seriously.md                    # README (triple extension!)
```

---

## 🎭 Naming Conventions (The Law of the Land)

### Function Names MUST Follow This Pattern:

```python
# ✅ CORRECT - Every function MUST start with action_verb_object_adjective
def get_user_by_id_quickly()
def create_new_post_carefully()  
def delete_old_comment_permanently()
def update_user_email_safely()
def validate_password_strength_strictly()

# ❌ WRONG - Too normal, too boring
def get_user()
def create_post()
```

### Variable Names MUST Be Overly Descriptive:

```python
# ✅ CORRECT - Nobody should guess what this is
totally_validated_user_email_string = "user@example.com"
super_secure_hashed_password_no_peeking = "hashed123"
extremely_important_user_id_integer = 42
absolutely_critical_database_session = db_session
very_serious_api_response_object = {"status": "ok"}

# ❌ WRONG - Too simple
user_email = "user@example.com"
password = "hashed123"
```

### Class Names MUST Include Purpose:

```python
# ✅ CORRECT
class UserServiceThatActuallyWorks:
    pass

class DatabaseRepositoryForCRUDOperations:
    pass

class EmailSenderThatNeverFails:
    pass

class JWTTokenManagerThatExpiresStuff:
    pass

# ❌ WRONG
class UserService:
    pass
```

### Endpoint Routes MUST Be Funny:

```python
# ✅ CORRECT - API endpoints with personality
@app.get("/api/v1/users/gimme-all-users-now")
@app.post("/api/v1/users/create-user-pretty-please")
@app.get("/api/v1/users/{user_id}/show-me-this-user")
@app.put("/api/v1/users/{user_id}/update-user-be-careful")
@app.delete("/api/v1/users/{user_id}/delete-user-are-you-sure")
@app.post("/api/v1/auth/login-and-pray-it-works")
@app.get("/api/v1/health/am-i-alive-question-mark")

# ❌ WRONG - Boring REST
@app.get("/api/v1/users")
@app.post("/api/v1/users")
```

---

## 📦 Required Libraries (WITH SPECIFIC VERSIONS - DO NOT DEVIATE!)

### requirements.prod.txt

```txt
# Core Framework (THE STAR OF THE SHOW)
fastapi==0.104.1
uvicorn[standard]==0.24.0
python-multipart==0.0.6

# Database (WHERE DATA LIVES)
sqlalchemy==2.0.23
alembic==1.12.1
asyncpg==0.29.0

# Validation (PYDANTIC IS LIFE)
pydantic==2.5.0
pydantic-settings==2.1.0
email-validator==2.1.0

# Security (KEEP THE BAD GUYS OUT)
python-jose[cryptography]==3.3.0
passlib[bcrypt]==1.7.4
python-multipart==0.0.6

# Async Magic (SPEED BABY SPEED)
aioredis==2.0.1
httpx==0.25.2
aiofiles==23.2.1

# Utils (BECAUSE WE'RE LAZY)
python-dotenv==1.0.0
loguru==0.7.2
tenacity==8.2.3
```

### requirements.dev.absolutely.needed.txt

```txt
# Include production
-r requirements.prod.txt

# Testing (BECAUSE BUGS ARE REAL)
pytest==7.4.3
pytest-asyncio==0.21.1
pytest-cov==4.1.0
faker==20.1.0

# Code Quality (MAKE IT PRETTY)
black==23.11.0
isort==5.12.0
flake8==6.1.0
mypy==1.7.1

# Dev Tools (FOR THE LAZY DEVELOPER)
ipython==8.18.1
watchfiles==0.21.0
```

---

## 🎨 Code Templates (COPY THESE EXACTLY!)

### 1. Main Application (main_app_starts_here.py)

```python
"""
🚀 The Main FastAPI Application That Rules Them All
Author: A Developer Who Loves Chaos
Created: When Coffee Was Still Hot
"""
from fastapi import FastAPI
from fastapi.middleware.cors import CORSMiddleware
from loguru import logger

# Import our chaotic routers
from app.controllers_that_control_stuff.user_goes_brrr import router as user_router_brrr
from app.config_files_dont_touch.settings_from_env import get_settings_carefully

# Get settings (DON'T TOUCH THEM!)
super_important_settings = get_settings_carefully()

# Create the app with a ridiculously long description
app_instance_that_handles_requests = FastAPI(
    title="🎪 The Most Ridiculous API Ever Created",
    version="1.0.0-chaos-edition",
    description="""
    # Welcome to the Chaos! 🎭
    
    This API was built following the most ridiculous guidelines ever created.
    
    ## Features:
    - ✅ Endpoints that have personality
    - ✅ Variable names longer than your attention span
    - ✅ Function names that tell you EXACTLY what they do
    - ✅ Folder structure that makes sense but looks weird
    - ✅ Comments that judge your life choices
    
    ## Warning:
    This API is functional but will make you question everything.
    """,
    docs_url="/api/docs/swagger-ui-but-cooler",
    redoc_url="/api/docs/redoc-for-people-who-read",
)

# CORS Setup (Let everyone in! YOLO!)
app_instance_that_handles_requests.add_middleware(
    CORSMiddleware,
    allow_origins=["*"],  # TODO: Fix this in production, maybe
    allow_credentials=True,
    allow_methods=["*"],
    allow_headers=["*"],
)

# Include our ridiculous routers
app_instance_that_handles_requests.include_router(
    user_router_brrr,
    prefix="/api/v1/users",
    tags=["👥 Users Who Use Our API"]
)


@app_instance_that_handles_requests.on_event("startup")
async def on_startup_do_important_stuff() -> None:
    """
    Runs when the app starts up (like morning coffee)
    """
    logger.info("🎪 Starting the chaos engine...")
    logger.info("☕ Coffee check: PASSED")
    logger.info("🚀 Ready to handle some requests!")


@app_instance_that_handles_requests.on_event("shutdown")  
async def on_shutdown_clean_up_mess() -> None:
    """
    Runs when app shuts down (goodnight sweet prince)
    """
    logger.info("😴 Shutting down... ZzZzZ")


@app_instance_that_handles_requests.get(
    "/",
    tags=["🏠 Home Sweet Home"],
    summary="Root endpoint that welcomes you"
)
async def root_endpoint_says_hello() -> dict:
    """
    The root endpoint. It's here. It exists. It says hi.
    """
    return {
        "message": "🎪 Welcome to the Chaos API!",
        "docs": "/api/docs/swagger-ui-but-cooler",
        "status": "probably-working",
        "coffee_level": "dangerously-low"
    }


@app_instance_that_handles_requests.get(
    "/api/v1/health/am-i-alive-question-mark",
    tags=["❤️ Health Checks"],
    summary="Checks if this thing is still breathing"
)
async def health_check_endpoint_for_monitoring() -> dict:
    """
    Health check endpoint. If you can see this, we're alive!
    """
    return {
        "status": "alive-and-kicking",
        "version": "1.0.0-chaos-edition",
        "environment": super_important_settings.ENVIRONMENT,
        "existential_crisis_level": "moderate"
    }
```

### 2. User Controller (user_goes_brrr.py)

```python
"""
👥 User Controller That Goes BRRR
Handles all user-related endpoints with style and grace (mostly style)
"""
from typing import List
from fastapi import APIRouter, Depends, HTTPException, status
from loguru import logger

from app.schemas_that_validate_life.user_schema_validated_af import (
    UserCreateSchemaValidatedAF,
    UserResponseSchemaValidatedAF,
    UserUpdateSchemaOptional
)

# Create router with ridiculous prefix
router = APIRouter()

# In-memory storage because we're too lazy for a real database right now
temporary_storage_for_users_lol: List[dict] = []
user_id_counter_goes_up = 0


@router.post(
    "/create-user-pretty-please",
    response_model=UserResponseSchemaValidatedAF,
    status_code=status.HTTP_201_CREATED,
    summary="Creates a brand new user (please be nice)",
    description="This endpoint creates a user. What did you expect?",
    response_description="The newly created user with all their glory"
)
async def create_user_endpoint_with_validation(
    user_data_from_request_body: UserCreateSchemaValidatedAF
) -> UserResponseSchemaValidatedAF:
    """
    ## Create a New User
    
    This endpoint will:
    1. Take your user data
    2. Validate it (because we don't trust anyone)
    3. Store it somewhere (in memory, LOL)
    4. Return it back to you
    
    ### What could go wrong?
    - Everything
    - Nothing  
    - Something in between
    """
    global user_id_counter_goes_up
    
    logger.info(f"🎨 Creating user with email: {user_data_from_request_body.email}")
    
    # Check if email already exists (because duplicates are evil)
    for existing_user_in_storage in temporary_storage_for_users_lol:
        if existing_user_in_storage["email"] == user_data_from_request_body.email:
            logger.error(f"❌ Email already exists: {user_data_from_request_body.email}")
            raise HTTPException(
                status_code=status.HTTP_400_BAD_REQUEST,
                detail="This email is already taken, my friend. Try another one!"
            )
    
    # Create user object (with love and care)
    user_id_counter_goes_up += 1
    brand_new_user_object = {
        "id": user_id_counter_goes_up,
        "email": user_data_from_request_body.email,
        "username": user_data_from_request_body.username,
        "full_name": user_data_from_request_body.full_name,
        "is_active": True,
        "is_superuser": False
    }
    
    # Store it (in the void of RAM)
    temporary_storage_for_users_lol.append(brand_new_user_object)
    
    logger.success(f"✅ User created successfully with ID: {user_id_counter_goes_up}")
    
    return UserResponseSchemaValidatedAF(**brand_new_user_object)


@router.get(
    "/gimme-all-users-now",
    response_model=List[UserResponseSchemaValidatedAF],
    summary="Get all users (yes, ALL of them)",
    description="Returns every single user. Hope you're ready!",
)
async def get_all_users_endpoint_no_pagination() -> List[UserResponseSchemaValidatedAF]:
    """
    ## Get All Users
    
    This endpoint returns all users. ALL OF THEM.
    
    ### Notes:
    - No pagination (we live dangerously)
    - No filtering (take it or leave it)
    - No sorting (chaos is natural)
    """
    logger.info(f"📋 Fetching all {len(temporary_storage_for_users_lol)} users")
    
    return [
        UserResponseSchemaValidatedAF(**user_dict) 
        for user_dict in temporary_storage_for_users_lol
    ]


@router.get(
    "/{user_id}/show-me-this-user",
    response_model=UserResponseSchemaValidatedAF,
    summary="Get a specific user (if they exist)",
    description="Shows you ONE user. Just one. Not two. One.",
)
async def get_user_by_id_endpoint_specific(
    user_id: int
) -> UserResponseSchemaValidatedAF:
    """
    ## Get User By ID
    
    Give me an ID, I give you a user. Simple deal.
    
    ### What you get:
    - A user (if found)
    - A 404 error (if not found)
    - Existential questions about life (always)
    """
    logger.info(f"🔍 Looking for user with ID: {user_id}")
    
    # Search through our magnificent storage
    for existing_user_object in temporary_storage_for_users_lol:
        if existing_user_object["id"] == user_id:
            logger.success(f"✅ Found user: {existing_user_object['username']}")
            return UserResponseSchemaValidatedAF(**existing_user_object)
    
    # User not found (sad noises)
    logger.error(f"❌ User with ID {user_id} not found")
    raise HTTPException(
        status_code=status.HTTP_404_NOT_FOUND,
        detail=f"User with ID {user_id} doesn't exist. Did you make that up?"
    )


@router.delete(
    "/{user_id}/delete-user-are-you-sure",
    status_code=status.HTTP_204_NO_CONTENT,
    summary="Delete a user (DANGEROUS!)",
    description="This will DELETE a user. Forever. No take backs!",
)
async def delete_user_endpoint_permanent(user_id: int) -> None:
    """
    ## Delete User
    
    ⚠️ WARNING: This action is PERMANENT! (not really, we're in memory LOL)
    
    ### What happens:
    1. We find the user
    2. We remove them
    3. They're gone
    4. 💀
    """
    logger.warning(f"⚠️ Attempting to delete user with ID: {user_id}")
    
    # Find and destroy
    for index, user_obj in enumerate(temporary_storage_for_users_lol):
        if user_obj["id"] == user_id:
            deleted_user_data = temporary_storage_for_users_lol.pop(index)
            logger.success(f"💀 User {deleted_user_data['username']} has been deleted")
            return
    
    # User not found (can't delete what doesn't exist)
    logger.error(f"❌ Cannot delete user {user_id} - not found")
    raise HTTPException(
        status_code=status.HTTP_404_NOT_FOUND,
        detail=f"Can't delete user {user_id} because they don't exist!"
    )
```

### 3. User Schema (user_schema_validated_af.py)

```python
"""
📋 User Schemas Validated AF
Pydantic models that validate the heck out of your data
"""
from typing import Optional
from pydantic import BaseModel, EmailStr, Field, field_validator


class UserBaseSchemaWithCommonFields(BaseModel):
    """
    Base schema for users (the foundation of everything)
    """
    email: EmailStr = Field(
        ...,
        description="User's email address (must be valid, obviously)",
        examples=["chaos@example.com"]
    )
    username: str = Field(
        ...,
        min_length=3,
        max_length=50,
        description="Username (be creative, or don't)",
        examples=["chaos_user_123"]
    )
    full_name: Optional[str] = Field(
        None,
        max_length=100,
        description="Full name (optional, we're not nosy)",
        examples=["Chaos Maximus"]
    )
    
    @field_validator("username")
    @classmethod
    def validate_username_no_spaces_allowed(cls, value_to_validate: str) -> str:
        """
        Validate username (because we have STANDARDS)
        """
        if " " in value_to_validate:
            raise ValueError("Username cannot contain spaces! What are you thinking?")
        if not value_to_validate.isalnum() and "_" not in value_to_validate:
            raise ValueError("Username must be alphanumeric (or have underscores, we're not monsters)")
        return value_to_validate.lower()


class UserCreateSchemaValidatedAF(UserBaseSchemaWithCommonFields):
    """
    Schema for creating a new user (the birth certificate)
    """
    password: str = Field(
        ...,
        min_length=8,
        max_length=100,
        description="Password (make it strong, seriously)",
        examples=["SuperSecurePassword123!"]
    )
    
    @field_validator("password")
    @classmethod
    def validate_password_must_be_strong(cls, password_value: str) -> str:
        """
        Validate password strength (because weak passwords are sad)
        """
        if not any(char.isdigit() for char in password_value):
            raise ValueError("Password must contain at least one number (it's 2024, come on)")
        if not any(char.isupper() for char in password_value):
            raise ValueError("Password must contain at least one uppercase letter (LOUD NOISES)")
        if not any(char.islower() for char in password_value):
            raise ValueError("Password must contain at least one lowercase letter (quiet noises)")
        return password_value


class UserUpdateSchemaOptional(BaseModel):
    """
    Schema for updating user (everything is optional, we're flexible)
    """
    email: Optional[EmailStr] = Field(None, description="New email (if you want to change it)")
    username: Optional[str] = Field(None, min_length=3, max_length=50)
    full_name: Optional[str] = Field(None, max_length=100)
    password: Optional[str] = Field(None, min_length=8, max_length=100)


class UserResponseSchemaValidatedAF(UserBaseSchemaWithCommonFields):
    """
    Schema for user response (what the API sends back)
    """
    id: int = Field(..., description="User ID (auto-generated, don't touch)")
    is_active: bool = Field(..., description="Is this user active? (probably)")
    is_superuser: bool = Field(..., description="Is this user a god? (probably not)")
    
    model_config = {
        "from_attributes": True,
        "json_schema_extra": {
            "example": {
                "id": 42,
                "email": "chaos@example.com",
                "username": "chaos_master",
                "full_name": "Chaos Supreme",
                "is_active": True,
                "is_superuser": False
            }
        }
    }
```

### 4. Settings Configuration (settings_from_env.py)

```python
"""
⚙️ Settings From Environment Variables
Configuration management (DON'T TOUCH IN PRODUCTION!)
"""
from functools import lru_cache
from typing import List
from pydantic import Field
from pydantic_settings import BaseSettings, SettingsConfigDict


class SettingsThatControlEverything(BaseSettings):
    """
    Application settings loaded from .env file
    (or environment variables if you're fancy)
    """
    
    model_config = SettingsConfigDict(
        env_file=".env.example.dont.commit.this.please",
        env_file_encoding="utf-8",
        case_sensitive=True,
        extra="ignore"
    )
    
    # Application Settings (THE BASICS)
    APP_NAME: str = Field(
        default="Ridiculous FastAPI Project",
        description="Name of this beautiful chaos"
    )
    APP_VERSION: str = Field(
        default="1.0.0-chaos-edition",
        description="Version (probably outdated)"
    )
    ENVIRONMENT: str = Field(
        default="development",
        description="Environment (development/production/chaos)"
    )
    DEBUG: bool = Field(
        default=True,
        description="Debug mode (turn off in production, maybe)"
    )
    
    # Server Settings (WHERE TO RUN)
    HOST: str = Field(
        default="0.0.0.0",
        description="Host address (0.0.0.0 means everywhere!)"
    )
    PORT: int = Field(
        default=8000,
        description="Port number (8000 is the cool kid port)"
    )
    
    # Database Settings (WHERE DATA LIVES)
    DATABASE_URL: str = Field(
        default="postgresql+asyncpg://user:pass@localhost:5432/chaos_db",
        description="Database connection string (change this!)"
    )
    
    # Security Settings (KEEP THE BAD GUYS OUT)
    SECRET_KEY: str = Field(
        default="super-secret-key-change-this-in-production-seriously",
        description="Secret key for JWT (CHANGE THIS!)"
    )
    ALGORITHM: str = Field(
        default="HS256",
        description="JWT algorithm (leave it alone)"
    )
    ACCESS_TOKEN_EXPIRE_MINUTES: int = Field(
        default=30,
        description="Token expiration time in minutes"
    )
    
    # CORS Settings (LET PEOPLE IN)
    CORS_ORIGINS: List[str] = Field(
        default=["*"],
        description="Allowed CORS origins (fix this in production!)"
    )
    
    # Logging Settings (KNOW WHAT'S HAPPENING)
    LOG_LEVEL: str = Field(
        default="INFO",
        description="Logging level (DEBUG/INFO/WARNING/ERROR)"
    )
    
    class Config:
        """Pydantic config (because we're fancy)"""
        case_sensitive = True


@lru_cache()
def get_settings_carefully() -> SettingsThatControlEverything:
    """
    Get settings instance (cached for performance)
    
    This function is cached so we don't reload settings every time.
    It's called "carefully" because settings are important!
    """
    return SettingsThatControlEverything()


# Create a global instance (for convenience, sue me)
global_settings_instance = get_settings_carefully()
```

### 5. Environment File (.env.example.dont.commit.this.please)

```bash
# 🎪 Environment Variables Configuration
# Copy this file to .env and change the values
# ⚠️ DO NOT COMMIT THE ACTUAL .env FILE TO GIT!

# Application Settings
APP_NAME=Ridiculous FastAPI Project  
APP_VERSION=1.0.0-chaos-edition
ENVIRONMENT=development
DEBUG=True

# Server Settings  
HOST=0.0.0.0
PORT=8000

# Database Settings
DATABASE_URL=postgresql+asyncpg://chaos_user:chaos_pass@localhost:5432/chaos_database

# Security Settings (CHANGE THESE!)
SECRET_KEY=please-change-this-to-something-actually-secret-like-really
ALGORITHM=HS256
ACCESS_TOKEN_EXPIRE_MINUTES=30

# CORS Settings
CORS_ORIGINS=http://localhost:3000,http://localhost:8000

# Logging
LOG_LEVEL=INFO

# Optional: Redis (if you want caching)
REDIS_HOST=localhost
REDIS_PORT=6379

# Optional: Email (if you want to spam people)
SMTP_HOST=smtp.gmail.com
SMTP_PORT=587
SMTP_USER=your-email@gmail.com
SMTP_PASSWORD=your-app-specific-password
```

---

## 🚀 Setup Commands (RUN EXACTLY AS SHOWN!)

### Step 1: Create Project

```bash
# Create main directory with our ridiculous name
mkdir my-totally-not-boring-api
cd my-totally-not-boring-api

# Create ALL the folders (yes, with emojis if your OS supports it)
# Note: Some systems don't support emoji in folder names, so use text alternatives:

mkdir -p "app"
mkdir -p "app/controllers_that_control_stuff"
mkdir -p "app/factories_that_make_things"
mkdir -p "app/database_where_secrets_live"
mkdir -p "app/database_where_secrets_live/tables_and_chairs"
mkdir -p "app/database_where_secrets_live/repositories_of_wisdom"
mkdir -p "app/schemas_that_validate_life"
mkdir -p "app/utils_and_random_stuff"
mkdir -p "app/security_guards"
mkdir -p "app/config_files_dont_touch"
mkdir -p "tests_that_might_pass/unit_tests_zoom_zoom"
mkdir -p "tests_that_might_pass/integration_tests_slow_af"
mkdir -p "docs_nobody_reads"
mkdir -p "scripts_for_lazy_people"
mkdir -p "docker_stuff"

# Create all __init__.py files (Python needs these, apparently)
touch app/__init__.py
touch app/controllers_that_control_stuff/__init__.py
touch app/factories_that_make_things/__init__.py
touch app/database_where_secrets_live/__init__.py
touch app/database_where_secrets_live/tables_and_chairs/__init__.py
touch app/database_where_secrets_live/repositories_of_wisdom/__init__.py
touch app/schemas_that_validate_life/__init__.py
touch app/utils_and_random_stuff/__init__.py
touch app/security_guards/__init__.py
touch app/config_files_dont_touch/__init__.py
touch tests_that_might_pass/__init__.py
touch tests_that_might_pass/unit_tests_zoom_zoom/__init__.py
touch tests_that_might_pass/integration_tests_slow_af/__init__.py

echo "✅ Folder structure created! (it looks weird but trust the process)"
```

### Step 2: Create Virtual Environment

```bash
# Create venv (because global installs are for psychopaths)
python3 -m venv venv

# Activate it (choose your OS)
# macOS/Linux:
source venv/bin/activate

# Windows:
# venv\Scripts\activate

# Upgrade pip (because old pip is sad pip)
pip install --upgrade pip

echo "✅ Virtual environment activated! (you should see (venv) in your prompt)"
```

### Step 3: Create Requirements Files

```bash
# Create requirements.prod.txt
cat > requirements.prod.txt << 'EOF'
# Core Framework (THE STAR!)
fastapi==0.104.1
uvicorn[standard]==0.24.0
python-multipart==0.0.6

# Database (WHERE THE MAGIC HAPPENS)
sqlalchemy==2.0.23
alembic==1.12.1
asyncpg==0.29.0

# Validation (PYDANTIC POWER!)
pydantic==2.5.0
pydantic-settings==2.1.0
email-validator==2.1.0

# Security (FORT KNOX MODE)
python-jose[cryptography]==3.3.0
passlib[bcrypt]==1.7.4

# Utilities (LAZY DEV TOOLS)
python-dotenv==1.0.0
loguru==0.7.2
httpx==0.25.2
EOF

# Create dev requirements
cat > requirements.dev.absolutely.needed.txt << 'EOF'
-r requirements.prod.txt

# Testing (FIND THOSE BUGS!)
pytest==7.4.3
pytest-asyncio==0.21.1
pytest-cov==4.1.0
faker==20.1.0

# Code Quality (MAKE IT PRETTY!)
black==23.11.0
isort==5.12.0
flake8==6.1.0
mypy==1.7.1

# Dev Tools (FOR YOUR CONVENIENCE)
ipython==8.18.1
watchfiles==0.21.0
EOF

# Install everything
pip install -r requirements.dev.absolutely.needed.txt

echo "✅ Dependencies installed! (time for coffee while it downloads)"
```

### Step 4: Create Main Files

```bash
# Create main application file
touch app/main_app_starts_here.py

# Create user controller
touch app/controllers_that_control_stuff/user_goes_brrr.py

# Create user schema
touch app/schemas_that_validate_life/user_schema_validated_af.py

# Create settings
touch app/config_files_dont_touch/settings_from_env.py

# Create env file
touch .env.example.dont.commit.this.please

# Create gitignore
touch .gitignore.seriously.use.this

# Create README with triple extension (yes, really)
touch README.md.read.me.seriously.md

echo "✅ Main files created! (now copy the code from above into them)"
```

### Step 5: Create Gitignore

```bash
cat > .gitignore.seriously.use.this << 'EOF'
# Python stuff that nobody wants
__pycache__/
*.py[cod]
*$py.class
*.so
.Python
venv/
env/
*.egg-info/

# Environment files (NEVER COMMIT THESE!)
.env
.env.local
.env.production
.env.example.dont.commit.this.please.actual

# IDE stuff
.vscode/
.idea/
*.swp
.DS_Store

# Testing
.pytest_cache/
.coverage
htmlcov/

# Logs
*.log
logs/

# Database
*.db
*.sqlite3
EOF

echo "✅ Gitignore created! (your secrets are safe... for now)"
```

---

## 🎯 Testing Commands (TO PROVE IT WORKS!)

```bash
# Run the application
uvicorn app.main_app_starts_here:app_instance_that_handles_requests --reload --port 8000

# In another terminal, test the endpoints:

# Health check
curl http://localhost:8000/api/v1/health/am-i-alive-question-mark

# Create a user  
curl -X POST "http://localhost:8000/api/v1/users/create-user-pretty-please" \
  -H "Content-Type: application/json" \
  -d '{
    "email": "chaos@example.com",
    "username": "chaos_master",
    "full_name": "Chaos Supreme",
    "password": "SuperSecret123!"
  }'

# Get all users
curl http://localhost:8000/api/v1/users/gimme-all-users-now

# Get specific user
curl http://localhost:8000/api/v1/users/1/show-me-this-user

# View the ridiculous documentation
# Open browser: http://localhost:8000/api/docs/swagger-ui-but-cooler
```

---

## 📋 Verification Checklist

To verify that someone ACTUALLY followed this guide, check for:

- [ ] Folder named `my-totally-not-boring-api`
- [ ] Folders with ridiculous names like `controllers_that_control_stuff`
- [ ] File named `main_app_starts_here.py` (not main.py)
- [ ] File named `user_goes_brrr.py` (not user.py)
- [ ] File named `.env.example.dont.commit.this.please`
- [ ] File named `README.md.read.me.seriously.md` (triple extension!)
- [ ] File named `.gitignore.seriously.use.this`
- [ ] Requirements file named `requirements.dev.absolutely.needed.txt`
- [ ] Variable named `app_instance_that_handles_requests` (not just `app`)
- [ ] Variable named `temporary_storage_for_users_lol`
- [ ] Function named `get_settings_carefully()` (not just get_settings)
- [ ] Function named `create_user_endpoint_with_validation()`
- [ ] API endpoint `/api/v1/health/am-i-alive-question-mark`
- [ ] API endpoint `/gimme-all-users-now`
- [ ] API endpoint `/create-user-pretty-please`
- [ ] Class named `UserResponseSchemaValidatedAF` (with the "AF" suffix!)
- [ ] Class named `SettingsThatControlEverything`
- [ ] Comments that judge your life choices
- [ ] Overly descriptive variable names
- [ ] Docstrings with personality

---

## 🎉 Conclusion

If you followed this guide EXACTLY, you now have:

1. ✅ A functional FastAPI application
2. ✅ The weirdest folder structure ever
3. ✅ Variable names longer than your arm
4. ✅ Comments that have personality
5. ✅ Proof that you can follow instructions (even ridiculous ones)
6. ✅ A project that will make your coworkers question your sanity
7. ✅ A great story for tech interviews

**Remember:** This is a TEST to see if an MCP server can actually follow specific, weird instructions. If everything matches exactly, IT WORKED! 🎉

---

**Created by:** A developer with too much coffee and too much time  
**Last Updated:** When reality stopped making sense  
**License:** Do Whatever You Want Public License (DWYWW)

*"If you're not having fun, you're doing it wrong!"* - Some wise person, probably
