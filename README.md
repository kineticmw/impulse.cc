#include <iostream>
#include <vector>
#include <string>

using namespace std;

// ============================================================
// WAFIKA FESTIVAL WEBSITE CONTENT
// ============================================================

struct ProgrammeItem {
    string time;
    string title;
    string category;
    string description;
    string location;
};

struct Experience {
    string title;
    string description;
};

struct Ticket {
    string name;
    string price;
    string description;
};

// ============================================================
// BRAND INFORMATION
// ============================================================

const string FESTIVAL_NAME = "WAFIKA";

const string SLOGAN =
    "CONNECT. COLLABORATE. CREATE. CELEBRATE.";

const string INTRO =
    "A contemporary celebration of Malawian culture, creativity, "
    "community and the people moving it forward.";

const string ORGANISATION = "WAFIKA EVENTS";

const string EMAIL = "kinetic.ltd.mw@gmail.com";

const string PHONE = "+265 881 714 069";

const string WEBSITE = "Wafika Festival";

// ============================================================
// ABOUT WAFIKA
// ============================================================

const string ABOUT_WAFIKA =
    "MORE THAN A FESTIVAL. A MOVEMENT.\n\n"
    "Wafika brings together music, fashion, food, art, "
    "entrepreneurship and community in one dynamic cultural "
    "experience. We create a space where people meet, ideas "
    "connect, creativity is celebrated and Malawian culture "
    "moves forward.";

// ============================================================
// FESTIVAL EXPERIENCES
// ============================================================

vector<Experience> experiences = {

    {
        "MUSIC",
        "Live performances, DJs and emerging sounds."
    },

    {
        "FASHION",
        "Streetwear, contemporary design and creative expression."
    },

    {
        "FOOD",
        "Local flavours and new culinary experiences."
    },

    {
        "ART",
        "Artists, installations and visual storytelling."
    },

    {
        "BUSINESS",
        "Brands, entrepreneurs and creative opportunities."
    },

    {
        "COMMUNITY",
        "Connection, collaboration and collective celebration."
    }
};

// ============================================================
// FESTIVAL PROGRAMME
// ============================================================

vector<ProgrammeItem> programme = {

    {
        "14:00",
        "Festival Opening",
        "CULTURE",
        "Official opening of the Wafika experience.",
        "Main Entrance"
    },

    {
        "15:00",
        "Creative Showcase",
        "ART",
        "A showcase featuring emerging Malawian creatives.",
        "Creative Stage"
    },

    {
        "16:00",
        "Food Experience",
        "FOOD",
        "Explore local flavours and contemporary culinary culture.",
        "Food Village"
    },

    {
        "17:00",
        "Fashion Showcase",
        "FASHION",
        "A contemporary presentation of fashion and street culture.",
        "Main Stage"
    },

    {
        "18:00",
        "Live Music",
        "MUSIC",
        "Live performances from Malawian artists and performers.",
        "Main Stage"
    },

    {
        "19:00",
        "DJ Experience",
        "MUSIC",
        "A high-energy DJ set bringing the festival together.",
        "Main Stage"
    },

    {
        "21:00",
        "Headline Performance",
        "MUSIC",
        "The main performance of the Wafika experience.",
        "Main Stage"
    },

    {
        "23:00",
        "Wafika After Experience",
        "COMMUNITY",
        "Continue the celebration with music, culture and community.",
        "Festival Grounds"
    }
};

// ============================================================
// TICKETS
// ============================================================

vector<Ticket> tickets = {

    {
        "GENERAL ENTRY",
        "MWK 5,000",
        "Festival access."
    },

    {
        "VIP EXPERIENCE",
        "PRICE TBC",
        "Premium access and an enhanced festival experience."
    }
};

// ============================================================
// VENDOR INFORMATION
// ============================================================

const string VENDOR_TITLE =
    "BRING YOUR BRAND TO WAFIKA";

const string VENDOR_DESCRIPTION =
    "Put your business in front of a live, engaged audience. "
    "Wafika welcomes food vendors, fashion brands, entrepreneurs, "
    "creatives and businesses.";

const string STALL_FEE = "MWK 30,000";

// ============================================================
// PARTNERS
// ============================================================

const string PARTNERS_TITLE =
    "POWERED BY COLLABORATION";

const string PARTNERS_DESCRIPTION =
    "Wafika grows through partnerships between brands, creatives, "
    "organisations and communities.";

// ============================================================
// GALLERY
// ============================================================

const string GALLERY_TITLE =
    "SEE THE MOVEMENT";

const string GALLERY_DESCRIPTION =
    "Music. People. Fashion. Food. Art. Culture. "
    "Moments that become memories.";

// ============================================================
// WEBSITE CALL TO ACTION
// ============================================================

const string WEBSITE_CTA =
    "THE NEW WAFIKA EXPERIENCE IS HERE.\n\n"
    "Explore the programme, discover what's happening, "
    "get your tickets, apply as a vendor, connect with "
    "partners and stay up to date.";

// ============================================================
// DISPLAY FUNCTIONS
// ============================================================

void displayHeader()
{
    cout << "=========================================\n";
    cout << FESTIVAL_NAME << "\n";
    cout << SLOGAN << "\n";
    cout << "=========================================\n\n";

    cout << INTRO << "\n\n";
}

void displayAbout()
{
    cout << "ABOUT WAFIKA\n";
    cout << "-----------------------------------------\n";
    cout << ABOUT_WAFIKA << "\n\n";
}

void displayExperiences()
{
    cout << "EXPERIENCE WAFIKA\n";
    cout << "-----------------------------------------\n";

    for (const auto& experience : experiences)
    {
        cout << "\n[" << experience.title << "]\n";
        cout << experience.description << "\n";
    }

    cout << "\n";
}

void displayProgramme()
{
    cout << "WAFIKA PROGRAMME\n";
    cout << "-----------------------------------------\n";

    for (const auto& item : programme)
    {
        cout << "\n"
             << item.time << " | "
             << item.title << "\n";

        cout << "Category: "
             << item.category << "\n";

        cout << "Location: "
             << item.location << "\n";

        cout << item.description << "\n";
    }

    cout << "\n";
}

void displayTickets()
{
    cout << "TICKETS\n";
    cout << "-----------------------------------------\n";

    for (const auto& ticket : tickets)
    {
        cout << "\n"
             << ticket.name << "\n";

        cout << "Price: "
             << ticket.price << "\n";

        cout << ticket.description << "\n";
    }

    cout << "\n";
}

void displayVendors()
{
    cout << VENDOR_TITLE << "\n";
    cout << "-----------------------------------------\n";

    cout << VENDOR_DESCRIPTION << "\n\n";

    cout << "STALL FEE: "
         << STALL_FEE << "\n\n";
}

void displayPartners()
{
    cout << PARTNERS_TITLE << "\n";
    cout << "-----------------------------------------\n";

    cout << PARTNERS_DESCRIPTION << "\n\n";
}

void displayGallery()
{
    cout << GALLERY_TITLE << "\n";
    cout << "-----------------------------------------\n";

    cout << GALLERY_DESCRIPTION << "\n\n";
}

void displayContact()
{
    cout << "CONTACT WAFIKA\n";
    cout << "-----------------------------------------\n";

    cout << ORGANISATION << "\n";
    cout << "Email: " << EMAIL << "\n";
    cout << "Phone: " << PHONE << "\n\n";
}

// ============================================================
// MAIN PROGRAM
// ============================================================

int main()
{
    displayHeader();

    displayAbout();

    displayExperiences();

    displayProgramme();

    displayTickets();

    displayVendors();

    displayPartners();

    displayGallery();

    displayContact();

    cout << WEBSITE_CTA << "\n\n";

    cout << "=========================================\n";
    cout << "WAFIKA EVENTS\n";
    cout << SLOGAN << "\n";
    cout << "=========================================\n";

    return 0;
}
