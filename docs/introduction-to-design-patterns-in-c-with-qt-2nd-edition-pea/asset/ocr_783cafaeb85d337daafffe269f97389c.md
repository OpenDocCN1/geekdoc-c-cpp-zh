Business School, a School of Art and Design, campuses abroad, and many specialized offices so that the organizational chart has become quite complex and promises to become more so. Figure 8.4 shows an abbreviated and simplified subchart of today's Suffolk University.

![](bbox=[0.125, 0.23, 0.875, 0.475])

FIGURE 8.4 Suffolk University Organizational Chart

Each box in this chart is a component. It may be a composite and have subcomponents which, in turn, may be composite or simple components. For example, the PresidentOffice has individual employees (e.g., the president and his assistants) and suboffices (e.g., DiversityServices). The leaves of this tree are the individual employees of the organization.

You can use the Composite pattern to model this structure. Each node of the tree can be represented by an object of type orgUnit.

```
class OrgUnit : public QObject {
public:
    QString getName();
    double getSalary();
private:
    QString m_Name;
    double m_Salary;
};
```