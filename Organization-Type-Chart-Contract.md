# OrganizationType in BirSign Chart API / Webhooks (6.0.3)

BirSign stores an explicit OrganizationType for each Department. After the
matching server API is deployed, GET /Api/ManageChartApi/GetDepartmentTreeWithDetails
includes organizationType (JSON number) on EVERY node, including children.

| Value | OrganizationType | Meaning |
|---|---|---|
| 0 | Organization | Organization (managerial) |
| 1 | Deputy | Deputy |
| 2 | Department | Department |
| 3 | Section | Section |

The field is also available in DepartmentCreated and DepartmentUpdated
webhook payloads as department.organizationType. DepartmentDeleted only
carries departmentId, since the record has already been removed.

Consumers using MapIdeaHub.BirSign.SharedKernel 6.0.3 can check
the nullable enum MapIdeaHub.BirSign.SharedKernel.Enums.OrganizationType?
on DepartmentApiDto. Example for .NET Core and .NET Framework:

~~~csharp
using MapIdeaHub.BirSign.SharedKernel.Dtos;
using MapIdeaHub.BirSign.SharedKernel.Enums;

void Check(DepartmentApiDto department)
{
    if (department.OrganizationType is null)
    {
        // Old server API. Do not infer Organization=0.
        return;
    }

    if (department.OrganizationType is OrganizationType.Organization
        or OrganizationType.Deputy)
    {
        // Eligible for initial managerial calendar; app-specific policy wins.
    }

    foreach (var child in department.Children)
        Check(child);
}
~~~

API compatibility: one OPTIONAL JSON member has been added without
renaming or deleting existing members. Old extensions ignore the new field.
New extensions using an old BirSign API see null (not Organization), so
consumers can distinguish missing type from the enum value zero.
The NetCore and NetFramework extension packages both depend on the same
version of SharedKernel. Upgrade the application extension/SharedKernel
to 6.0.3 to use this property.

Keep inbound unsigned webhooks behind a network allowlist and deduplicate
by EventId. Do not derive the organizational category from Persian names
or hierarchy depth.