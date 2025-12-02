```mermaid
classDiagram

%% ===============================
%%        PACKAGE: FAMILY TREE
%% ===============================

class FamilyMember {
    +int Id
    +string Name
    +double Latitude
    +double Longitude
    +FamilyMember Mother
    +FamilyMember Father
    +List~FamilyMember~ Children
    +FamilyMember(int id, string name, double lat, double lon)
    +void AddChild(FamilyMember child)
}

class FamilyTreeNode {
    +FamilyMember Member
    +FamilyTreeNode Parent
    +List~FamilyTreeNode~ Children
    +FamilyTreeNode(FamilyMember member)
    +void AddChild(FamilyTreeNode child)
}

class FamilyTree {
    -Dictionary~int, FamilyTreeNode~ nodes
    +FamilyTree()
    +void AddMember(FamilyMember member)
    +FamilyTreeNode GetNode(int id)
    +List~FamilyTreeNode~ GetAncestors(int id)
    +List~FamilyTreeNode~ GetDescendants(int id)
    +bool HasCycles()
}

FamilyTree "1" --> "*" FamilyTreeNode
FamilyTreeNode "1" --> "*" FamilyTreeNode : children
FamilyTreeNode "1" --> "1" FamilyMember

FamilyMember "1" --> "*" FamilyMember : children
FamilyMember --> FamilyMember : mother
FamilyMember --> FamilyMember : father


%% ===============================
%%          PACKAGE: UI (WinForms)
%% ===============================

class MainForm {
    +MainForm()
    +void InitializeMap()
    +void LoadFamilyData()
}

class Program {
    +static void Main()
}

class MemberManagerControl {
    +MemberManagerControl()
    +void LoadMemberList()
    +void AddMember()
    +void DeleteMember()
}

class FamilyManagerControl {
    +FamilyManagerControl()
    +void LoadFamilyTree()
    +void AddRelation()
}

class FamilyDataControl {
    +FamilyDataControl()
    +void DisplayMemberData(FamilyMember member)
}

Program --> MainForm
MainForm --> MemberManagerControl
MainForm --> FamilyManagerControl
MainForm --> FamilyDataControl
MemberManagerControl --> FamilyMember
FamilyManagerControl --> FamilyTree
FamilyDataControl --> FamilyMember


%% ===============================
%%          PACKAGE: GRAPH
%% ===============================

class GeographicGraph {
    -const double EARTH_RADIUS_KM
    -List~FamilyMember~ vertices
    -Dictionary~int, List~Tuple~int,double~~ adjacencyList

    +GeographicGraph()
    +void AddMember(FamilyMember member)
    +static double CalculateDistance(double lat1, double lon1, double lat2, double lon2)
    +List~FamilyMember~ GetAllMembers()
    +List~Tuple~FamilyMember,double~~ GetDistancesFrom(int id)
    +Tuple~FamilyMember, FamilyMember, double~ FindClosestPair()
    +Tuple~FamilyMember, FamilyMember, double~ FindFarthestPair()
    +double CalculateAverageDistance()
    +List~Tuple~FamilyMember,double~~ FindMembersWithinRadius(int centerId, double radius)
    +void PrintDistanceMatrix()
}

GeographicGraph --> FamilyMember
MainForm --> GeographicGraph : uses
FamilyDataControl --> GeographicGraph : displays distances

