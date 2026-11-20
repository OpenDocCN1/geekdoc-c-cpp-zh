```
virtual void secureRequest() = 0;
virtual ~SecureSubject() = default;
};

// RealSubject that requires controlled access.
class SecureRealSubject : public SecureSubject {
public:
    void secureRequest() override {
        std::cout << "SecureRealSubject: Processing secure request." << std::e
    }
};

// Protection Proxy that authenticates before delegating.
class ProtectionProxy : public SecureSubject {
private:
    std::unique_ptr<SecureRealSubject> realSubject;
    std::string userRole;

    bool hasAccess() const {
        // In a real system, implement robust role checking here.
        return userRole == "admin";
    }

public:
    ProtectionProxy(const std::string& role)
        : userRole(role), realSubject(std::make_unique<SecureRealSubject>()) {

    void secureRequest() override {
        if (hasAccess()) {
            std::cout << "ProtectionProxy: Access granted." << std::endl;
            realSubject->secureRequest();
        } else {
            std::cout << "ProtectionProxy: Access denied." << std::endl;
        }
    }
};

int main() {
    std::unique_ptr<SecureSubject> adminProxy = std::make_unique<ProtectionPro
    std::unique_ptr<SecureSubject> userProxy = std::make_unique<ProtectionProx
    std::cout << "Admin proxy: " << std::endl;
```